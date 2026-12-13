# 07. 桌面可编程宿主运行时（`launcher.host.v1` · Protocol v2）

> **定位**：Prism L2 激进扩展层。Launcher3 退化为**无头系统能力底座 + Quickstep 手势外壳**，允许独立进程的主题插件自带任意 UI 框架（Compose / Canvas / Flutter / C++ Vulkan / Godot / WebView），通过 Android 原生 **`SurfaceControlViewHost`** 零拷贝嵌入主屏，并由宿主代理原生 `AppWidgetHost`、壁纸模糊/视差、状态栏明暗与 Quickstep 多任务联动。

---

## 1. AIDL 协议 v2（`com.aurora.prism.launcher.host`）

### 1.1 `IPrismLauncherHost`（宿主暴露给客体）
| 分类 | 方法 | 说明 |
|---|---|---|
| 应用与图标 | `getInstalledApps()` / `launchApp(...)` / `launchShortcut(...)` / `openAppIcon(...)` / `getNotificationCount(...)` | 跨多用户/分身获取应用与角标；图标经 `ParcelFileDescriptor` 管道流式传 PNG |
| 原生小部件代理 | `getAvailableWidgets()` / `allocateAndBindWidget(...)` / `placeWidgetOverlay(id, page, boundsPx, alpha)` / `updateWidgetViewport(page, scrollPx, pageW)` / `removeWidget(id)` | 宿主持有 `BIND_APPWIDGET` 与 `LauncherWidgetHolder`，按客体坐标在透明叠加层渲染真实 `AppWidgetHostView` 并随翻页 60/120fps 同步平移（单客体上限 16 个） |
| 系统深融合 | `setSystemBarsAppearance(lightStatus, lightNav)` / `setWallpaperOffset(xOffset, xStep)` / `setWallpaperBlur(blurRadiusDp)` | 动态同步状态栏/导航栏图标明暗、壁纸视差与 API 31+ `Window.setBackgroundBlurRadius` 毛玻璃模糊 |
| 系统动作与持久化 | `openSystemSearch()` / `expandNotifications()` / `openWallpaperPicker()` / `readState` / `writeState` / `registerCallback` | 按包隔离的 KV 存储（单值 ≤ 128 KiB）与 `oneway` 实时事件推送 |

### 1.2 `IPrismGuestSurfaceService`（客体实现）
- `attachSurface(hostToken, displayId, w, h, hostBridge)` → 返回 `SurfaceControlViewHost.SurfacePackage`
- `resizeSurface(w, h)` / `onLifecycleEvent(RESUME/PAUSE/HOME_KEY/BACK_KEY)` / `detachSurface()`
- `onSystemTransition(targetState, progress)`：与 Launcher3 `StateManager` 同步（进入 `OVERVIEW` 多任务或 `ALL_APPS` 时宿主自动隐藏客体与小部件叠加层，返回 `NORMAL` 无缝恢复）

---

## 2. 安全隔离、熔断与整套主题联动
- **死亡秒级回退 + 熔断器**：`DeathRecipient` 触发后立即卸载客体与小部件层、清零壁纸模糊并恢复原生桌面；30 秒内连续崩溃 3 次自动熔断；存在 `/data/system/prism/safe_mode.flag` 时强制禁用客体。
- **整套主题一键联动**：单个 `.prism` 包可同时声明 `system.statusbar.v1`（`system/statusbar.json`）与 `launcher.host.v1`（`system/launcher_host.json`），一键同步切换状态栏、客体桌面、配色与动效。
