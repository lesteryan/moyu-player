# moyu-player

macOS Dock 图标动态渲染实验：把 Android / iPhone 投屏画面实时写入 Dock 图标。

## 工具

| 工具 | 源码 | 功能 |
|------|------|------|
| `dock-scrcpy` | `dock-scrcpy.swift` | 将设备画面投到 Dock 图标（可多图标拼接）。Android 走 scrcpy + ScreenCaptureKit 捕获 scrcpy 窗口；iPhone/iPad 走 AVFoundation 直接捕获 USB 设备画面 |

## 构建

```bash
swiftc -O -o dock-scrcpy dock-scrcpy.swift -framework ScreenCaptureKit -framework AVFoundation -framework CoreMediaIO
```

## 运行

```bash
./start.sh                # 双 Dock 图标模式（推荐）
./dock-scrcpy 0           # 单独启动 master
./dock-scrcpy 1           # 单独启动 viewer
```

依赖：

- Android：本地 scrcpy 构建（默认 `../3rd/android-testing/scrcpy`，可用 `SCRCPY_DIR` 环境变量覆盖）+ USB 连接的设备（adb）
- iPhone/iPad：USB 连接即可，无需额外工具
- 启动时自动检测，优先 iOS 设备，没有则走 Android
- `start.sh` 需要 `jq`（读配置里的窗口数）

## dock-scrcpy 架构

master/viewer + 共享内存，单 SCStream：

- **master (index 0)** — 计算所有 crop 的 bounding box，启动 scrcpy 带 `--crop=bbox`（服务端第一次裁剪），用单条 SCStream 捕获 scrcpy 窗口并渲染所有 crop：自己的 crop 直接设为 Dock 图标，其余缩放为 128×128 BGRA 写入 `/tmp/dock-scrcpy-frame-<i>.raw`（mmap，头部 seq + 模式标记：viewer 据此知道是否 iOS 模式，iOS 下点 Dock 图标不发 adb tap）。管理 scrcpy 生命周期，提供 Settings 菜单（⌘,）。每 5s 轮询设备屏幕状态：熄屏时停流省电并伪装图标，亮屏自动恢复。
- **viewer (index ≥1)** — 纯共享内存读取器，120Hz 轮询 seq 头（8 字节读，廉价），变化时才拷贝像素并更新自己的 Dock 图标，完全不使用 ScreenCaptureKit。
- **状态占位图标** — 等待时 hourglass、设备断连时 iphone.slash、crop 超出手机屏幕时 exclamationmark.triangle（此时不启动 scrcpy，从菜单切 profile 或改 Settings 即可）、熄屏时伪装成 Phone/Photos 系统图标，不再冻结最后一帧。
- **省电** — 设备熄屏时自动停流，亮屏恢复。
- **iOS 模式** — 检测到 USB iPhone/iPad 时用 AVFoundation 直接捕获，不需要 scrcpy/adb；无触控反馈。
- **断连自愈** — USB 断开时 master 退出重启，新 master 每 10s 重启 adb server 并重试，循环直到设备回来。
- `start.sh` — 循环运行 master，每轮按配置重启 viewers；master 以退出码 2 请求重启（换新进程是修复 SCK 中毒连接的唯一可靠手段，Settings Apply 也走此路径热生效）。

## 菜单（master）

- **黑屏 / 亮屏（⌘D）** — 单个切换项，只关手机面板、设备保持唤醒、投屏不断。标题随当前状态变化（从 `dumpsys SurfaceFlinger` 读内置屏 `powerMode`）。启动时是否黑屏由 Settings 里"启动时关闭手机屏幕"决定。仅 Android。
- **图标亮度滑块** — 调整 Dock 图标画面的明暗（0.2–1.5），纯本地渲染，不改手机亮度，自动保存。
- **Profile ▸** — 保存的多套 crop 区域（如「横屏」视频 widget、「竖屏」浮窗），⌘1…⌘9 切换（自动重启生效）；「管理 Profile…」打开 Settings。
- **Settings…（⌘,）** — 顶部 Profile 下拉框选择要编辑的 profile（不重启），「另存为…」用当前编辑的值新建 profile（原 profile 不动），「删除」移除。所有改动是草稿，Apply 一次写盘并激活下拉框选中的 profile 后重启；Cancel 全部丢弃。
- 点击 Dock 图标 → 点按对应 crop 中心（暂停/播放，仅 Android）。

## 配置

`~/.config/dock-scrcpy.conf`（JSON），每个 window 条目对应一个 Dock 图标的 crop 区域（Android 屏幕坐标，建议正方形）：

```json
{
  "windows": [
    {"w": 562, "h": 562, "x": 34, "y": 250},
    {"w": 562, "h": 562, "x": 624, "y": 250}
  ],
  "turnScreenOff": true,
  "brightness": 0.8,
  "profile": "横屏",
  "profiles": [
    {"name": "横屏", "windows": [{"w": 562, "h": 562, "x": 34, "y": 250}, {"w": 562, "h": 562, "x": 624, "y": 250}]},
    {"name": "竖屏", "windows": [{"w": 522, "h": 522, "x": 590, "y": 218}, {"w": 522, "h": 522, "x": 590, "y": 740}]}
  ]
}
```

- `windows`：当前生效的 crop（以它为准，手改有效；当前 profile 会跟它同步）。⚠️ 手改 `profile` 切换时记得同时改 `windows`，否则旧 `windows` 会覆盖新 profile——切换最好走菜单
- 配置文件 JSON 写坏时程序用默认值运行且**不会保存**（保护你的 profiles），修好后重启即可
- `profiles` / `profile`：保存的 crop 集合与当前激活名。竖屏浮窗把画面切成上下两块，上半给左图标、下半给右图标
- `turnScreenOff`：启动时是否关闭手机面板
- `brightness`：图标亮度增益（可选，默认 1.0，由菜单滑块写入）
- `device`：可选，`ios` / `android` 强制设备类型，默认自动

可通过 master 的 Settings 菜单（⌘,）修改：每个 Window 旁的"框选…"按钮会 adb 截图手机屏幕，在截图上拖拽即可框出正方形 crop；Apply 前会按 `adb shell wm size` 校验 crop 是否超出手机屏幕，越界会弹窗拦下；Apply 后自动重启生效（经 start.sh 运行时）。

## 已知的坑

详见 [CLAUDE.md](CLAUDE.md)，重点：

- scrcpy 窗口不能完全离屏（SDL/Metal 跳过渲染 → SCK 零帧），需留 1px 在屏内
- scrcpy 启动期重建窗口会毒化进程级 SCK 连接，需等窗口稳定 1.5s 再附流，失败换进程
- 重启 Dock 会断开已运行进程的图标更新通道，顺序必须是：停进程 → 重启 Dock → 再启动
- 进程退出前先 `setActivationPolicy(.accessory)`，否则可能留 ghost 图标
