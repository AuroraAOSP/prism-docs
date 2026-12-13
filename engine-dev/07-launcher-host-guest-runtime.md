# 07. 桌面可编程宿主运行时（`launcher.host.v1` · Route C）

> **定位**：Prism L2 激进扩展层。Launcher3 退化为**无头系统能力底座 + Quickstep 手势外壳**，允许独立进程的主题插件自带任意 UI 框架（Compose / Canvas / Flutter / C++ Vulkan / Godot / WebView），通过 Android 原生 **`SurfaceControlViewHost`** 零拷贝嵌入主屏窗口。

---

## 1. 宿主-客体架构图

- **宿主（Launcher3）**：保留全面屏手势（Quickstep）、Recents、壁纸与安全看门狗；读取 `/data/system/prism/active/system/launcher_host.json`，在 `DragLayer` 中挂载全屏 `SurfaceView`，通过 `IPrismGuestSurfaceService` 绑定客体服务并注入 `IPrismLauncherHost` 能力桥。
- **客体（独立进程 `:prism_guest`）**：调用 `SurfaceControlViewHost(ctx, display, hostToken)` 渲染自定义桌面，返回 `SurfacePackage` 交给宿主 `SurfaceView.setChildSurfacePackage(pkg)` 零拷贝合成。

---

## 2. AIDL 能力桥接协议（`com.aurora.prism.launcher.host`）

### 2.1 `IPrismLauncherHost`（宿主暴露给客体）
| 方法 | 说明 |
|---|---|
| `getInstalledApps()` | 跨多用户/分身返回全部可启动应用（`PrismAppInfo`） |
| `launchApp(pkg, cls, userId, sourceBounds)` | 通过宿主 `LauncherApps` 启动应用并附带开启动画锚点矩形 |
| `launchShortcut(pkg, shortcutId, userId)` | 启动应用快捷方式 |
| `openAppIcon(pkg, cls, userId, sizePx)` | 通过 `ParcelFileDescriptor` 管道流式传输 PNG 图标，规避 Binder 1MB 上限 |
| `getNotificationCount(pkg, userId)` | 读取实时通知未读数 |
| `readState(key)` / `writeState(key, value)` | 按客体包名隔离的持久化 KV 存储（单值 ≤ 128 KiB） |
| `openSystemSearch()` / `expandNotifications()` / `openWallpaperPicker()` | 触发系统搜索、下拉通知栏与壁纸设置 |
| `registerCallback(IPrismHostCallback)` | 订阅应用增删、角标变更与深浅色/取色实时推送 |

### 2.2 `IPrismGuestSurfaceService`（客体实现）
- Intent Action：`com.aurora.prism.action.LAUNCHER_GUEST_SURFACE`
- 方法：`attachSurface(hostToken, displayId, w, h, hostBridge)`、`resizeSurface(w, h)`、`onLifecycleEvent(RESUME/PAUSE/HOME_KEY/BACK_KEY)`、`detachSurface()`

---

## 3. 安全隔离与熔断看门狗（`PrismGuestViewportController`）

1. **进程隔离**：客体运行在独立进程，OOM/Native Crash 绝不拖死 Launcher3 与全面屏手势。
2. **死亡秒级回退**：`IBinder.DeathRecipient` 触发后立即隐藏 `SurfaceView` 并恢复原生 `Workspace` + `Hotseat`。
3. **挂载超时看门狗**：默认 `2500ms` 内未返回 `SurfacePackage` 自动中止并回退原生桌面。
4. **熔断器**：`30s` 内连续崩溃 `3` 次自动熔断，锁定原生桌面直到下一次主题代际（`generation.txt`）切换。
5. **安全模式最高优先级**：存在 `/data/system/prism/safe_mode.flag` 时彻底禁止绑定客体。
