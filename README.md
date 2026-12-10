# MPRIS Lyrics on GNOME

在 GNOME 顶栏显示本地播放器的同步歌词。

播放信息全部来自本地 MPRIS（D-Bus），**不需要任何音乐服务账号**、
Client ID 或登录步骤。任何支持 MPRIS 的本地播放器都可以使用：
Spotify、网易云、VLC、浏览器网页播放器等。

## 特性

- 🎵 **本地 MPRIS**：不依赖第三方服务账号，播放信息全部来自 D-Bus
- 🔍 **多播放器自动识别**：自动检测所有音乐类 MPRIS 播放器，跟随当前播放的那个；浏览器不会被误选
- 🎼 **多歌词源评分**：本地 `.lrc`、网易云、LRCLIB 三源并行，综合评分选优，而不是"谁先返回用谁"
- 🛡️ **防错配**：精确比较版本标记（Live / Remix / 说唱版 / 年份），宁可不显示也不强行匹配翻唱版
- 简 **繁简自动转换**：按系统语言自动处理简体/繁体显示
- ⏯️ **状态感知**：暂停/停止/切歌时顶栏正确更新；间奏保留上一句歌词
- ⚙️ **可定制**：位置、字号、颜色、最大长度等均可在扩展设置中调整

## 目录

- [使用前提](#使用前提)
- [安装](#安装)
- [使用](#使用)
  - [显示行为](#显示行为)
  - [扩展设置](#扩展设置)
- [配置](#配置)
  - [config.yaml](#configyaml)
  - [环境变量](#环境变量)
  - [固定单个播放器](#固定单个播放器)
- [歌词来源与评分](#歌词来源与评分)
- [工作原理](#工作原理)
- [常用命令与排查](#常用命令与排查)
- [卸载](#卸载)
- [项目说明](#项目说明)

## 使用前提

1. 任意支持 MPRIS 的本地播放器
2. `gdbus`（GLib 自带；Debian/Ubuntu 包名 `libglib2.0-bin`）
3. GNOME Shell 45 / 46 / 47

## 安装

```sh
chmod +x install.sh
./install.sh
```

安装脚本会：

1. 安装管道脚本到 `~/.local/bin/mpris-lyrics-pipe`
2. 安装 GNOME 顶栏扩展并自动启用
3. 注册 systemd 用户服务 `mpris-lyrics.service`（无 systemd 时退化为登录自启）
4. 写入默认配置 `~/.config/mpris-lyrics/config.yaml`
5. 自动迁移旧版 `sptlrx` 安装（停止旧服务、迁移配置和扩展设置、清理旧文件）

自定义安装路径和输出文件：

```sh
PREFIX=/usr/local PIPE_PATH=/tmp/my-lyrics ./install.sh
```

> **第一次安装后需要重启 GNOME Shell 才会加载顶栏扩展：**
>
> - X11：按 `Alt+F2`，输入 `r`，回车
> - Wayland：注销并重新登录

## 使用

安装完成后无需其他操作：打开播放器播放音乐，顶栏即显示当前歌词行。

默认自动识别所有音乐类 MPRIS 播放器，优先跟随正在播放的那个；
都暂停时保留最后一次使用的播放器。多个音乐播放器之间按
「新开始播放的 > 当前播放器 > 其他正在播放的」仲裁。

### 显示行为

| 场景 | 顶栏显示 |
|------|---------|
| 正常播放 | 当前歌词行 |
| 间奏 / 空歌词行 | 保留上一句，直到下一句非空歌词出现 |
| 已匹配歌词、还没到第一句 | 歌曲名字 |
| 未匹配到歌词 | 歌曲名字；歌名不可用时显示 `♫` |
| 暂停 / 停止 | `⏸ Paused` / `⏹ Stopped`（可通过设置关闭） |
| 无播放器 | `⏹ No player` |

点击顶栏歌词打开菜单，选择 **Settings** 进入设置页。

### 扩展设置

在"扩展管理器"里找到 **MPRIS Lyrics** → 设置，或点击顶栏歌词 → **Settings**：

| 设置 | 说明 |
|------|------|
| Maximum text length | 顶栏最多显示多少个字符 |
| Hide when empty | 内容为空时是否隐藏 |
| Show playback status | 是否显示 `⏸` / `⏹` 状态 |
| Always show music icon | 是否在歌名和歌词前永久显示 `♫` |
| Panel position | 顶栏的左 / 中 / 右区域 |
| Panel order | 在同一区域内的排列顺序 |
| Font size | 字号，`0` 表示使用面板默认 |
| Text color | 文字颜色，例如 `#ffcc00` |
| Refresh interval | 读取歌词文件的间隔（毫秒） |

设置立即生效；修改位置或顺序时扩展会自动重建指示器。

## 配置

### config.yaml

安装脚本写入 `~/.config/mpris-lyrics/config.yaml`：

```yaml
player: mpris
mpris:
  players: []          # 空 = 自动识别所有音乐类 MPRIS 播放器
```

也可以配置本地歌词目录（文件名包含歌手和歌名即可，如
`~/Music/lyrics/歌手 - 歌名.lrc`）：

```yaml
local:
  folder: ~/Music/lyrics
```

本地 `.lrc` 匹配时会先做繁转简，再精确比较版本标记，并结合歌名、
歌手和 `mpris:length` 时长；版本不一致的候选会被排除。

修改配置后重启服务生效：

```sh
systemctl --user restart mpris-lyrics.service
```

### 环境变量

管道脚本支持以下环境变量（均有 `SPTLRX_*` 旧名兼容）：

| 变量 | 默认 | 说明 |
|------|------|------|
| `MPRIS_LYRICS_SOURCES` | `local,netease,lrclib` | 参与评分的歌词源，逗号分隔 |
| `MPRIS_LYRICS_OFFSET_MS` | `0` | 全局歌词偏移：正数提前，负数延后（毫秒） |
| `MPRIS_LYRICS_CHINESE_SCRIPT` | `auto` | `simplified` / `traditional` / `original`；`auto` 按系统语言判断 |
| `MPRIS_LYRICS_CONFIG` | 自动 | 配置文件路径（默认 `~/.config/mpris-lyrics/config.yaml`） |
| `MPRIS_LYRICS_DATA_DIR` | `~/.local/share/mpris-lyrics` | 数据文件目录 |

简繁自动判断规则：`zh_CN` / `zh_SG` 显示简体；`zh_TW` / `zh_HK` /
`zh_MO` 保留原文（通常为繁体）；其他语言保留原文。

环境变量可以写进 systemd 服务：

```sh
systemctl --user edit mpris-lyrics.service
```

```ini
[Service]
Environment=MPRIS_LYRICS_OFFSET_MS=100
Environment=MPRIS_LYRICS_SOURCES=local,netease,lrclib
```

然后：

```sh
systemctl --user daemon-reload
systemctl --user restart mpris-lyrics.service
```

### 固定单个播放器

默认自动检测所有播放器。如果想强制只用一个：

```sh
# 先查看本机的 MPRIS 总线名
busctl --user list | grep -i mpris

# 用总线名的后缀固定
MPRIS_PLAYER=<播放器后缀> ./install.sh
```

固定后配置写入 `mpris.players: [<播放器后缀>]`，之后也可以手动编辑
`config.yaml`。

## 歌词来源与评分

所有启用的歌词源都参与评分，**综合得分最高的候选胜出**：

```text
total = match（匹配分） + quality（质量分） + bonus（源加权）
```

- **match**：歌名、歌手、时长的匹配程度；版本标记（Live / Remix /
  年份等）不一致的候选直接排除
- **quality**：歌词行数、非空行比例、时间轴对歌曲时长的覆盖范围
- **bonus**：本地 `.lrc` 略高（+10）

如果最高分没有达到阈值，就显示空内容或 `♫`，不会强行使用翻唱、
Live、Remix 或版本不匹配的歌词。

> 完整的评分规则、模糊匹配和专辑音轨回退逻辑见
> [`CHANGES.md`](CHANGES.md) 和 [`mpris-lyrics-pipe`](mpris-lyrics-pipe)
> 源码注释。

## 工作原理

```text
播放器 --MPRIS/D-Bus--> mpris-lyrics-pipe --当前歌词行--> /tmp/mpris-lyrics
                              |                            |
                              |                            +--> GNOME 顶栏扩展
                              |
                              +--> 本地 .lrc / 在线歌词源
```

- 播放信息（歌名、歌手、进度、暂停状态）全部来自本地 MPRIS
- 管道每 100 ms 计算一次当前歌词行；扩展每 100 ms 读取一次输出文件
- 歌词按本地 MPRIS 播放位置同步，支持 `MPRIS_LYRICS_OFFSET_MS` 全局微调
- 安装脚本优先把管道注册为 systemd 用户服务，以 `unconfined` 身份运行，
  可以读取受 AppArmor 限制的 snap 播放器

## 常用命令与排查

```sh
# 服务状态 / 重启
systemctl --user status mpris-lyrics.service
systemctl --user restart mpris-lyrics.service

# 查看当前歌词输出 / 日志
cat /tmp/mpris-lyrics
tail -f /tmp/mpris-lyrics.log

# 扩展状态
gnome-extensions info mpris-lyrics@gnome-shell-extension

# 查看本机 MPRIS 播放器
busctl --user list | grep -i mpris
```

常见问题：

| 现象 | 排查 |
|------|------|
| 顶栏没有歌词 | 确认播放器正在播放且支持 MPRIS；`cat /tmp/mpris-lyrics` 看管道是否有输出 |
| 日志提示 `gdbus not found` | 安装 `libglib2.0-bin`（Debian/Ubuntu） |
| 扩展设置打不开 | 确认 `glib-compile-schemas` 可用，schema 已编译 |
| 歌词整体偏快/偏慢 | 设置 `MPRIS_LYRICS_OFFSET_MS`（见[环境变量](#环境变量)） |
| 某首歌匹配不到歌词 | 属正常保护行为：候选分数不足时不强行匹配，显示歌名或 `♫` |

## 卸载

```sh
rm ~/.local/bin/mpris-lyrics-pipe
rm -rf ~/.local/share/mpris-lyrics
rm -rf ~/.config/mpris-lyrics
rm ~/.config/autostart/mpris-lyrics.desktop 2>/dev/null
rm -f ~/.config/systemd/user/mpris-lyrics.service
systemctl --user daemon-reload
rm -rf ~/.local/share/gnome-shell/extensions/mpris-lyrics@gnome-shell-extension
rm -f ~/.local/share/glib-2.0/schemas/org.gnome.shell.extensions.mpris-lyrics.gschema.xml
glib-compile-schemas ~/.local/share/glib-2.0/schemas 2>/dev/null || true
```

如果安装时使用了自定义 `PREFIX`，schema 路径对应为
`$PREFIX/share/glib-2.0/schemas/`。

## 项目说明

### 仓库来源

本项目从 [`Haku060/sptlrx-lyrics-on-gnome`](https://github.com/Haku060/sptlrx-lyrics-on-gnome)
fork 后改造而来。原来的编译产物 `sptlrx` 已删除；当前版本把脚本、服务、
配置目录、输出文件和 GNOME 扩展 UUID 统一为 `mpris-lyrics` 前缀。
安装脚本会自动迁移旧安装。

### 相关文档

- [`CHANGES.md`](CHANGES.md)：从"第三方服务账号 + Web API"改造为
  "本地 MPRIS + 在线歌词"的完整实现细节
- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)：第三方资源
  （OpenCC、Lyricify Lyrics Helper、LRCLIB）的来源与许可证说明

> **AI 辅助说明：** 本项目在 AI 辅助下完成，包括代码改造、文档编写和调试。

歌词版权归各音乐平台及权利人所有，本项目只做播放时的歌词展示。