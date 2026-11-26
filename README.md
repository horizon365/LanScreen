<h1 align="center">LanScreen</h1>

<p align="center"><strong>Turn any phone or tablet into a real second monitor for your Mac.</strong><br>
<strong>把任何手机或平板变成 Mac 的扩展副屏 —— 副屏上无需安装任何软件。</strong></p>

<p align="center">
  <a href="https://lanscreen.deepthink.ltd/">Website</a> ·
  <a href="https://github.com/horizon365/LanScreen/releases/latest">Download</a> ·
  <a href="#english">English</a> ·
  <a href="#简体中文">简体中文</a>
</p>

<p align="center"><img src="assets/hero.jpg" alt="LanScreen turns a tablet and phone into extended second monitors for a Mac" width="760"></p>

---

## English

### What is LanScreen?

LanScreen is a free macOS menu-bar app that turns almost any device you already own — an Android tablet, an iPad, or an older phone — into a **real extended second monitor for your Mac**, using nothing but a browser on the second screen. There is **nothing to install** on the phone or tablet, no account to create, and no internet connection involved: frames travel directly over your local network or a USB cable.

Mirroring and casting tools only duplicate what is already on your Mac. LanScreen creates a genuine HiDPI virtual display that macOS lists in **System Settings → Displays** exactly like a physical monitor — you extend your desktop onto it, drag windows over, and work across two screens as usual. Think of it as a cross-device alternative to Sidecar and Duet, without the device lock-in: Sidecar only pairs with an iPad, Duet needs a client app on the second screen, while LanScreen works with any device that has a modern browser.

### Highlights

- **A real extended display, not a mirror** — up to 2960×1848 HiDPI; macOS treats it as a system display.
- **Sharp and smooth** — 60 fps end to end: hardware H.264 encode (VideoToolbox), hardware decode (WebCodecs) and WebGL rendering.
- **Nothing to install on the second device** — open the pairing address in the browser; no app, no account.
- **USB wired mode for near-zero latency** — frames travel over the cable, immune to Wi-Fi jitter, and the device charges while it works.
- **Works with any modern browser** — Android tablets and phones, iPad and iPhone, on Safari, Chrome, Edge or Samsung Internet.
- **Local and private** — peer-to-peer inside your LAN, no servers in the middle, no third-party SDK, no data collected.
- **Free, offline and open** — no sign-up, no tracking.

### How it works

```
macOS (LanScreen.app)
  CGVirtualDisplay  →  ScreenCaptureKit  →  VideoToolbox H.264 encoder
  (virtual monitor)     (60 fps capture)     (low-latency rate control)
                              |
                Embedded HTTP + WebSocket server (ports 8080 / 8081)
                              |
                  Wi-Fi (LAN)  or  USB cable
                              |
Second screen's browser
  WebSocket → WebCodecs VideoDecoder → WebGL canvas
  full screen  +  wake lock  +  automatic reconnect  (one static page / PWA)
```

### Download

| File | Mac |
| --- | --- |
| [LanScreen-1.2.2-arm64.dmg](https://github.com/horizon365/LanScreen/releases/latest/download/LanScreen-1.2.2-arm64.dmg) | Apple silicon (M1 / M2 / M3 / M4) |
| [LanScreen-1.2.2-x86_64.dmg](https://github.com/horizon365/LanScreen/releases/latest/download/LanScreen-1.2.2-x86_64.dmg) | Intel |

Not sure which to pick? Open the Apple menu → **About This Mac** and look at the **Chip** line: “Apple M…” means Apple silicon, “Intel” means Intel.

The app is ad-hoc signed, not notarized, so macOS blocks it once:

1. Open the DMG and drag **LanScreen** into **Applications**.
2. On macOS 14, right-click the app and choose **Open**; on macOS 15 or later, allow it under **System Settings → Privacy & Security → Open Anyway**.
3. Approve **Screen Recording** when macOS asks.

### What’s new in 1.2.2

- **Start/Stop no longer needs retries.** Stopping the old stream was fire-and-forget, so a new `startCapture()` could race the old `stopCapture()` on ScreenCaptureKit's shared display resources and fail intermittently — you had to click Start several times. 1.2.2 tracks the in-flight pipeline and awaits the old stream's full stop before attaching a new one.
- **Wake recovery is now reliable.** The old timestamp debounce swallowed the retry when the first post-wake rebuild failed (WindowServer not ready yet). 1.2.2 replaces it with a delayed, coalesced rebuild that retries on failure (capped at 5 attempts).

### What’s new in 1.2.1 (upgrade strongly recommended)

**v1.2 contained three sleep/wake crashes.** Every 1.2 DMG auto-exits after sleep → wake. All three fixed in 1.2.1:

- **AppKit main-thread trap** — ScreenCaptureKit's `didStopWithError` callback runs on a private queue; calling `NSWindow.close()` from there trapped. 1.2.1 hops to main before any AppKit touch.
- **CVPixelBuffer use-after-free** — The static-screen timer cached raw `CVPixelBuffer`s; SCK recycles its internal pixel pool across sleep, so the next timer fire dereferenced freed memory. 1.2.1 caches **encoded AnnexB `Data`** instead — zero dependency on SCK internals.
- **Stale AppKit references on detached windows** — Sleep detaches every `NSWindow` from WindowServer and tears down underlying `CGSConnection` objects. Calling `-close()` on a detached window walked freed AppKit state. 1.2.1 no longer calls `-close()` manually; it just drops the reference and lets AppKit handle teardown on `NSWindow.deinit`, which is the only path that tolerates the detached state.

### What’s new in 1.2

- **Typing finally feels local.** The virtual display used to be power-managed to sleep whenever no visible window sat on it, so frames trickled out at ~9 fps with 500ms gaps — every keystroke felt gummy. LanScreen now keeps a transparent keep-alive window on the virtual display: the median frame interval drops from **114ms to 17ms** (exactly one 60Hz frame) and a changing screen streams at a steady ~57 fps.
- **No encoder backlog.** The H.264 encoder now keeps only the newest frame while it is busy (latest-frame-wins), so a slow moment can never snowball into growing input lag.
- **Snappier USB transport.** TCP_NODELAY disables Nagle buffering — every frame is flushed the instant it is encoded.
- **Bitrate matches the preset.** Sharp 30 Mbps / Balanced 15 Mbps / Compatible 6 Mbps, instead of one-size-fits-all. Less wasted bandwidth, less decode pressure.
- **Better to older devices.** The **Compatible** preset (1480×924 @ 1×, 6 Mbps) is built for aging phones and tablets: a fifth of the Sharp mode’s decode load, still a smooth 60 fps. An old iPad or Android tablet that stuttered before should now just work.

### Requirements

- **Mac** — macOS 14 or later; Apple silicon or Intel. Screen Recording permission is required.
- **Second screen** — any device with a WebCodecs-capable browser: Safari (macOS, iOS, iPadOS), Chrome, Edge, or Samsung Internet. Nothing to install.
- **Wired mode (optional)** — an Android device with USB debugging enabled, plus `adb` on the Mac.

### Quick start

1. **Run LanScreen on your Mac.** A menu-bar icon appears, macOS gains a new virtual display, and a pairing card shows the address.
2. **Open that address in a browser** on the phone or tablet — `http://<your-mac-ip>:8080` (or `http://localhost:8080` in wired mode). The link is established instantly.
3. **Drag windows over.** Extend your desktop, go full screen, and arrange the new display under System Settings → Displays like any monitor.

### USB low-latency mode

Connect an Android device over USB, choose **Use a cable** from the LanScreen menu, and the app sets up port forwarding for you:

```
adb reverse tcp:8080 tcp:8080
adb reverse tcp:8081 tcp:8081
```

Then open `http://localhost:8080` on the device. Frames travel over the cable instead of Wi-Fi — ideal for gaming, live preview and presentations.

### FAQ

**How is this different from Sidecar or Duet?**
LanScreen doesn’t care what the second device is — an Android tablet, an older iPad, even a phone will do — and there is **nothing to install** on it, just a browser. Sidecar only pairs with an iPad, and Duet needs a client app on the second screen.

**Does it support iPhone and iPad?**
Yes — and **no browser settings are needed**. Open Safari on iOS or iPadOS and connect over Wi-Fi, right out of the box. The wired low-latency mode is currently Android-only.

**How are latency and image quality?**
Typically tens of milliseconds over LAN, and lower still in wired mode — since 1.2, interactive work like typing feels near-local. Resolution ranges from 2960×1848 HiDPI down to 1480×924, at 60 fps by default. Older or weaker devices should pick the **Compatible** preset (1480×924, 6 Mbps): much lighter to decode, still smooth.

**Is it safe? Are ports exposed to the internet?**
No. The service only listens on your local network (ports 8080 / 8081) and opens nothing to the internet; even devices on the same subnet need to know your pairing address to connect.

**Why is copyright-protected video (Netflix, Apple TV+) black?**
DRM-guarded playback is protected by the system, so screen capture only receives black frames. Regular web pages, documents, code editors and dev tools are unaffected.

**Can I use it over Wi-Fi instead of a cable?**
Yes — the second screen just has to share a local network with your Mac. **Safari on macOS / iOS / iPadOS works out of the box, no settings needed.** If you use Chrome or Edge on Android over LAN HTTP, the browser may ask for a trusted connection — in that case enable the browser's "treat insecure origin as secure" flag, or use the USB wired mode instead. For the lowest latency and the most stable result, USB wired mode is still recommended.

### Known limitations

- Display output only — tablet touch / S Pen cannot control the Mac yet.
- A single client at full quality; no audio.
- While streaming, DRM-protected playback blanks on every display.

### Links

- Website — https://lanscreen.deepthink.ltd/
- Releases — https://github.com/horizon365/LanScreen/releases

---

## 简体中文

### LanScreen 是什么？

LanScreen 是一款免费的 macOS 菜单栏应用，把手边**任何一台设备**——安卓平板、iPad，甚至一部旧手机——变成 Mac 的**真正的扩展副屏**，副屏上**不需要安装任何应用**，只要打开浏览器即可。无需注册账号，也无需联网：画面只在你的局域网或一根数据线内传输。

投屏工具只是把 Mac 画面复制一份，而 LanScreen 会创建一块 macOS 认可的 HiDPI 虚拟显示器，出现在「系统设置 → 显示器」里，和普通外接屏完全一样。你可以把桌面扩展过去、拖动窗口、全屏运行。它可以看作跨设备的 Sidecar / Duet 替代方案：Sidecar 只能配 iPad，Duet 要在副屏上装客户端，而 LanScreen 只要求副屏有一个现代浏览器。

### 亮点

- **真·扩展显示器，而不是投屏** —— 最高 2960×1848 HiDPI，被 macOS 识别为系统显示器。
- **清晰顺滑** —— 端到端 60 fps：VideoToolbox 硬件编码 + WebCodecs 硬件解码 + WebGL 上屏。
- **副屏零安装** —— 打开配对地址即可，不装应用、不注册账号。
- **USB 有线模式，延迟极低** —— 画面走线缆，不受无线抖动影响，同时给设备充电。
- **任何现代浏览器都能用** —— 安卓平板 / 手机、iPad、iPhone，Safari、Chrome、Edge、Samsung Internet 均可。
- **本地直连，保护隐私** —— 局域网内点对点传输，不经服务器、无第三方 SDK、不收集数据。
- **免费、离线、无追踪**。

### 工作原理

```
macOS（LanScreen.app）
  CGVirtualDisplay  →  ScreenCaptureKit  →  VideoToolbox H.264 编码
  （虚拟显示器）        （60 fps 采集）        （低延迟码率控制）
                              |
             内置 HTTP + WebSocket 服务（端口 8080 / 8081）
                              |
                    Wi-Fi（局域网）  或  USB 数据线
                              |
副屏浏览器
  WebSocket → WebCodecs VideoDecoder → WebGL 画布
  全屏 + 屏幕常亮 + 自动重连（单个静态页面 / PWA）
```

### 下载

| 文件 | 适用 Mac |
| --- | --- |
| [LanScreen-1.2-arm64.dmg](https://github.com/horizon365/LanScreen/releases/latest/download/LanScreen-1.2-arm64.dmg) | Apple 芯片（M1 / M2 / M3 / M4） |
| [LanScreen-1.2-x86_64.dmg](https://github.com/horizon365/LanScreen/releases/latest/download/LanScreen-1.2-x86_64.dmg) | Intel |

不确定选哪个？点左上角  → 「关于本机」→ 看「芯片」一栏：写着 Apple M… 就选 Apple 芯片，写着 Intel 就选 Intel。

应用为 ad-hoc 签名、未公证，首次打开会被 macOS 拦截一次：

1. 打开 DMG，把 **LanScreen** 拖进「应用程序」。
2. macOS 14 上右键点图标选「打开」；macOS 15 及以上到「系统设置 → 隐私与安全性」点「仍要打开」。
3. 按提示授予「屏幕录制」权限。

### 1.2.2 更新

- **Start/Stop 不再需要反复点。** 旧流停止是 fire-and-forget，新的 `startCapture()` 会跟旧的 `stopCapture()` 在 ScreenCaptureKit 共享的 display 资源上并发冲突、间歇性失败——之前要点好几次 Start。1.2.2 追踪 in-flight 管线，并在挂新流前 await 旧流完全停止。
- **睡眠唤醒恢复更可靠。** 旧的时间戳防抖会在唤醒后第一次重建失败（WindowServer 未就绪）时吞掉重试。1.2.2 换成延迟 + 合并 + 失败重试（上限 5 次）的恢复机制。

### 1.2.1 更新（强烈建议升级）

**v1.2 有三条睡眠/唤醒崩溃路径。** 所有 1.2 安装包在睡眠唤醒后会自动退出。1.2.1 全部修好：
- AppKit 主线程断言：SCK 的 `didStopWithError` 回调跑在私有队列，直接调 `NSWindow.close()` 会 trap。1.2.1 所有 AppKit 操作统一 hop 主线程。
- CVPixelBuffer 野指针：静态画面 timer 缓存原始 CVPixelBuffer，睡眠时 SCK 释放了内部 pixel pool，下次 timer 触发就踩野指针。1.2.1 改为缓存**已编码的 AnnexB Data**，彻底切断对 SCK 内部对象的依赖。
- detached NSWindow 野引用：睡眠后 WindowServer 把所有 NSWindow detach 掉、底层 CGSConnection 已释放，此时手动 `-close()` 走进 AppKit 野引用。1.2.1 不再手动 `-close()`，只置 nil 让 AppKit 在 `NSWindow.deinit` 路径上自己 tear down——这是 detach 后唯一可靠的处理方式。

### 1.2 更新内容

- **打字终于有了本地手感。** 之前虚拟显示器上没有可见窗口时会被系统省电休眠，推帧只有 ~9 fps 且夹杂 500ms 空窗，每次敲击都发粘。现在 LanScreen 在虚拟显示器上保留一扇透明的保活窗口：帧间隔中位数从 **114ms 降到 17ms**（正好一个 60Hz 帧），画面变化时稳定 ~57 fps。
- **编码不再积压。** H.264 编码器繁忙时只保留最新一帧（latest-frame-wins），短暂的卡顿不会滚雪球成越来越大的输入延迟。
- **USB 传输更快。** TCP_NODELAY 禁用 Nagle 缓冲，每帧编码完成即刻发出。
- **码率按档位匹配。** Sharp 30 Mbps / Balanced 15 Mbps / Compatible 6 Mbps，不再一刀切，带宽与解码压力都更省。
- **对老旧设备更友好。** **Compatible** 模式（1480×924 1×、6 Mbps）专为旧手机、旧平板准备：解码压力只有高清模式的五分之一，依旧流畅 60 fps。以前卡顿的老 iPad、老安卓平板现在可以直接用。

### 系统要求

- **Mac** —— macOS 14 或更高；Apple 芯片与 Intel 均可；需授予「屏幕录制」权限。
- **副屏** —— 支持 WebCodecs 的现代浏览器均可：Safari（macOS、iOS、iPadOS）、Chrome、Edge、Samsung Internet。无需安装任何应用。
- **有线模式（可选）** —— 开启 USB 调试的安卓设备，且 Mac 上可找到 `adb`。

### 三步上手

1. **在 Mac 上运行 LanScreen** —— 菜单栏出现图标，系统新增一块虚拟显示器，配对面板显示的地址。
2. **在副屏浏览器打开地址** —— `http://<Mac 的 IP>:8080`（有线模式为 `http://localhost:8080`），连接即刻建立。
3. **把窗口拖过去** —— 扩展桌面、全屏、多任务与普通外接屏完全一致，可在「显示器」里随意排列。

### USB 有线低延迟模式

用数据线连接安卓设备，在 LanScreen 菜单里选择「使用数据线」，应用会自动完成端口转发：

```
adb reverse tcp:8080 tcp:8080
adb reverse tcp:8081 tcp:8081
```

随后在设备浏览器打开 `http://localhost:8080`。画面走线缆而不是 Wi-Fi，适合游戏、实时预览、会议演示等对延迟敏感的场景。

### 常见问题

**和 Sidecar、Duet 有什么区别？**
LanScreen 不挑副屏设备：安卓平板、旧 iPad、甚至一部手机都能用，而且副屏**无需安装任何应用**。Sidecar 只能配 iPad，Duet 需要在副屏上装客户端。

**支持 iPhone 和 iPad 吗？**
支持，而且**无需在浏览器里额外设置任何开关**。iOS / iPadOS 上用 Safari 通过 Wi-Fi 即可开箱即用；USB 有线低延迟模式目前仅支持安卓。

**延迟和画质如何？**
局域网通常只有几十毫秒，USB 有线模式下更低——1.2 起打字等交互已接近本地手感。分辨率可选 2960×1848 HiDPI 到 1480×924，默认 60 fps。性能较弱的老旧设备建议选 **Compatible** 模式（1480×924、6 Mbps）：解码压力小，依旧流畅。

**安全吗？端口会暴露到公网吗？**
不会。服务只在局域网内监听（端口 8080 / 8081），不对外开放任何端口；即便同网段设备，也需要知道配对地址才能连接。

**为什么播放受版权保护的视频（Netflix、Apple TV+）是黑屏？**
受 DRM 保护的内容由系统保护，屏幕采集只能拿到黑帧；普通网页、文档、代码编辑器、开发工具都不受影响。

**不插线、只用 Wi-Fi 可以吗？**
可以，副屏与 Mac 处于同一局域网即可。**Safari（macOS / iOS / iPadOS）开箱即用，无需任何设置。** 若使用 Chrome 或 Edge 在安卓上通过局域网 HTTP 访问，浏览器可能会要求可信连接，此时可在浏览器里开启「将不安全来源视为安全」的开关，或者改用 USB 有线模式。追求最低延迟与最稳定表现，推荐使用 USB 有线模式。

### 已知限制

- 仅支持显示输出，副屏的触控 / S Pen 暂不能反向控制 Mac。
- 单客户端满画质传输；暂无音频。
- 推流期间，受 DRM 保护的播放会在所有屏幕上变黑。

### 相关链接

- 官网 —— https://lanscreen.deepthink.ltd/
- 发布页 —— https://github.com/horizon365/LanScreen/releases
