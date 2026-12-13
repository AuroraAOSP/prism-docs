# 08. 窗口管理 Host-Guest 运行时（`windowing.host.v1`）

> 面向 Prism 引擎与 AOSP 系统开发者。介绍基于 SystemUI + WMShell `TaskView` 的可编程多窗口容器架构。

## 1. 为什么在 SystemUI + WMShell 层做，而不是 Root + VirtualDisplay？

第三方多窗口应用（如 OneStep4）在无系统源码环境下只能依靠 Root / Magisk / `VirtualDisplay` 注入触摸和焦点。在 AuroraAOSP 中，SystemUI 原生持有 WMShell 的 `Optional<TaskViewFactory>`，因此 Prism 采用与桌面路线 C 一致的 **Host-Guest 架构**：

- **Trusted Host（SystemUI + WMShell）**：
  - `PrismWindowingController`（`CoreStartable`，注册于 `ReferenceSystemUIModule`）管理全屏工作区叠加层、`SurfaceControlViewHost` 宿主与看门狗。
  - `PrismTaskSlotManager` 通过 WMShell `TaskViewFactory.create(...)` 分配真实系统级 `TaskView`（单 Guest 上限 **8 个槽位**），具备原生触摸路由、IME 输入法焦点、零拷贝 SurfaceFlinger 合成、圆角裁剪与 `ValueAnimator` 同步主侧互换动画。
  - `PrismCornerGestureMonitor` 提供可配置的左上/右上角向内滑动触发区。
  - `PrismWindowingHostBridge` 暴露 `IPrismWindowingHost`（Protocol v1），安全桥接 `TaskView` 槽位、系统内置桌面列表与嵌入（`ACTION_MAIN + CATEGORY_HOME`）、`MediaSessionManager` 媒体控制、导航通知解析、剪贴板历史、跨应用 `ACTION_SEND` 分享、壁纸与 API 31+ `blurBehindRadius` 同步以及 128 KiB KV 存储。
- **Sandboxed Guest（`:prism_windowing_guest` 独立进程）**：
  - 实现 `IPrismWindowingGuestService`，可使用任意 UI 框架/语言（Kotlin/Compose、Flutter、C++/Vulkan）渲染工作区外框（顶栏、侧栏、设置页、动画编排），零系统特权。

## 2. 安全与容错边界

1. **槽位与存储硬上限**：最多 8 个活跃 `TaskView` 槽位（`MAX_TASK_SLOTS = 8`）；KV 单值上限 `128 KiB`。
2. **崩溃清理与熔断**：监听 `IBinder.DeathRecipient`，Guest 崩溃立即销毁全部 `TaskView` 槽位并退出工作区；60 秒内连续崩溃 3 次触发熔断并解绑。
3. **安全模式一键兜底**：存在 `/data/system/prism/windowing_safe_mode.flag` 时彻底禁用 Guest 绑定与角落触发。
