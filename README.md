# 🎵 LomsOS Music 🎵

**LomsOS 的音乐播放器应用** —— 选歌、播放、暂停、音量、自动下一首，窗口最小化或切到后台也继续放。

> ⚠️ **需要 [LomsOS](https://github.com/737max6/LomsOS) v1.2 或更高版本**
> 这不是独立播放器：它用到了 LomsOS v1.2 新增的应用接口（`tick()` / `event()`），
> 装在旧版 LomsOS 上不会正常播放。
>
> 想要独立跑的背景音乐播放器，用另一个仓库：[cc-music-player](https://github.com/737max6/cc-music-player)

## 长什么样

```
┌────────────────────────────────────────┐
│ 音乐  文件                               [-][=][x] │
├────────────────────────────────────────┤
│  ♪ Song A                              │
│  音量 1.5  扬声器 2  曲 1/3  播放 42%       │
│ >c (转)                              9B  │
│ *Song A                           1.2M  │
│  Song B                           1.5M  │
│                                        │
│ [上首][停止][下首][音量-][音量+][刷新]        │
└────────────────────────────────────────┘
```

## 怎么安装？

  1. 电脑上先装好 **LomsOS v1.2+**（[下载 / 安装这里](https://github.com/737max6/LomsOS)）
  2. 把本仓库的 `music.lua` 放进电脑的 `apps/` 目录
     （存档里 `computercraft/computer/<电脑ID>/apps/music.lua`）
  3. 进 LomsOS 后按 `F5` 重新扫描应用（或者重启），开始菜单和桌面上就会出现 **音乐**

也可以回到 CraftOS 命令行（在电脑上按 `Ctrl+T`）用 wget：

```
wget https://raw.githubusercontent.com/737max6/LomsOS-Music/main/music.lua /apps/music.lua
```

然后输入 `/os/main.lua` 回到桌面。

## 需要什么？

  * **LomsOS v1.2 或更高**（必须）
  * CC: Tweaked 1.100 或更高（测试版本 1.121）
  * 扬声器（直接贴在电脑旁边，或者用有线调制解调器接到线缆上的远程扬声器都行）
  * 音乐文件：`/music` 里的 `.dfpwm`
  * 中文界面需要 [CC UTF-8 Compat](https://github.com/Kondrashka177/CC-UTF8-Compat)

## 怎么放歌？

  1. 把 `.dfpwm` 文件放进电脑的 `/music` 目录
     （LomsOS 默认读 `/music`；没有 `/music` 时会试 `/home/user/music`）
  2. 可选：在 `/music/names.txt` 里写显示名，每行 `文件名=显示名`，例如
     ```
     song_01=I'm so crazy for youuu
     ```
     文件名请保持英文/数字（CC 里中文文件名会变 `?`）
  3. mp3 / ogg / flac 等不能直接播，先用**音乐转换工具**转成 `.dfpwm`
     （工具在[旧播放器仓库](https://github.com/737max6/cc-music-player)的 `tools/` 里）

没转换的文件也会列出来，但会标 `(转)`，不能播放。

## 怎么操作？

**键盘**

  * `↑↓` 选歌、`PageUp` / `PageDown` 翻页
  * `回车` 播放选中的歌 / 再按停止
  * `空格` 停止
  * `←→` 上一首 / 下一首
  * `=` / `-` 音量加 / 减
  * `r` 重新扫描 `/music`

**触摸 / 鼠标**

  * 点歌名：播放 / 停止（再点一次正在放的那首就是停止）
  * 底部按钮：`[上首] [停止] [下首] [音量-] [音量+] [刷新]`
  * 右侧滚动条：点哪儿跳哪儿

**特点**

  * 播放时窗口标题变成 `♪ 歌名`，状态行显示 音量 / 扬声器数量 / 第几首 / 进度
  * 播完自动下一首，歌单循环
  * 窗口**最小化**或切到别的窗口时**继续播放**，关窗口才停止
  * 没有扬声器、没有歌、文件不能播都会给提示
  * 默认读 `/music`，也可以终端里 `open music /别的目录`

## 需要 LomsOS v1.2 的哪些东西？

  * `tick()`：每秒调用一次（负责在后台继续喂扬声器）
  * `event()`：接收 `speaker_audio_empty` / `peripheral` / `peripheral_detach` 系统事件
  * 这两个接口在 LomsOS v1.2 才加进 `os/wm.lua` 和 `os/main.lua`；
    旧版 LomsOS 不会调用它们，所以放几秒就没声了或不会自动下一首

## 许可证

**MIT**（见 `LICENSE`）

## AI使用

脚本由Deepseek编写

# 本程序绝对没有木马/病毒！
