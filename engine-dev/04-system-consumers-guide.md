# 04. 系统通道消费者接入与维护指南

> **适用场景**：修改现有 Framework / SystemUI / Launcher 通道钩子，或为 Prism 新增一个系统级通道消费者。

---

## 1. 现有消费者代码落点速查表

| 通道 / 产物 | 核心类与 Hook 点 | 关键机制与注意事项 |
|---|---|---|
| `system.icons.v1`（系统图标） | `PrismIconRegistry.java` → `ResourcesImpl.loadDrawable` | **必须保持 `android.content.res` 包级私有**，防止触发 `@FlaggedApi`/`UnflaggedApi` 检查失败 |
| `system.icons.v1`（桌面图标） | `PrismLauncherIcons.kt` → `LauncherIconProvider.getIconPackDrawable` | `launcher_map.json` 值为裸文件名；仅解码 PNG/WebP |
| `system.audio.v1` | `PrismAudioEffects.java` → `SoundEffectsHelper.java` | 支持 10 个标准 FX 键；`THEME_CHANGED` 接收器带 **5 秒节流** |
| `system.haptics.v1` | `PrismHaptics.kt` → `SliderHapticFeedbackProvider.kt` | 读取 `haptics.json` 调整滑块与交互震动反馈 |
| `system.qs_header.v1` | `PrismQsHeader.kt` → `ShadeHeaderController.kt` | 读取 `qs_header/config.json`，支持 4 个时段（6-11 / 12-17 / 18-21 / 22-5） |
| `system.udfps.v1` | `PrismUdfpsIcon.kt` / `PrismUdfpsOverlayView` / `PrismUdfpsSection` | `SystemUI/proguard.flags` 必须 keep `UdfpsKeyguardView`；`cerro` HBM 叠加层路径目前休眠 |
| `system.lockscreen.v1` | `PrismLockScreenConfig` / `KeyguardWidgetHostController` / `PrismClockThemeStartable` | 控制锁屏时钟样式与微件宿主 |
| `system.motion.v1` | PixelMotionSuite 钩子（Launcher + SystemUI） | 读取 `motion.json`，驱动 7 个原语：`opening`、`homeLanding`、`workspaceShift`、`pageRecoil`、`recentsDock`、`ambientAod`、`splashLayers` |
| 音量面板 | `StyledVolumePanelLook` | 读取 `volume_panel.json` + `glass.json`；支持 5 种样式（`DEFAULT`/`EXPANDABLE`/`ONE_UI`/`MYUI`/`COLOR_OS`），保留 `VolumeDialogSliderType.App` |
| 电源菜单 | `AuroraPowerMenuComposeDialog` | 读取 `power_menu.json` + `glass.json`；纯 Compose 网格布局，零 `lineage-sdk` 依赖 |

---

## 2. 编写新系统消费者的 6 条铁律

1. **安全模式首位判断**：每次刷新缓存前先检查 `/data/system/prism/safe_mode.flag`，存在即直接返回 `null`/默认配置。
2. **基于 `generation.txt` 缓存失效**：禁止每次渲染帧都解析 JSON 或打开文件；缓存当前读取到的 `generation` 整数，配合 `500ms` 或 `2s` 节流检查 `generation.txt` 变化后再重载。
3. **异常全吞并回退**：JSON 缺字段、类型不匹配、图片损坏、文件被并发替换均必须 `try-catch` 后静默回退 AOSP 默认实现，**绝对禁止在 `system_server` / `SystemUI` / `Launcher` 中抛出未捕获异常**。
4. **Framework API 洁癖**：在 `frameworks/base` 中新增的内部辅助类，若不需要跨包暴露，一律保持 package-private；确需跨包调用的，使用 `@hide` 且避免改动公开签名。
5. **验证 R8 裁剪**：凡是在 SystemUI 或 Settings 中通过反射、XML 布局类名或 Dagger 间接引用的新类，必须在对应 `proguard.flags` 中显式 `-keep`，并在编完 product dex 后反查确认类未被 R8 剥离。
6. **避免热路径磁盘 IO**：`ResourcesImpl.loadDrawable`、桌面滚动、音量条拖动属于高频热路径，所有位图/配置必须在内存做 LRU 或轻缓存，不能在主线程反复 `File.exists()`。
