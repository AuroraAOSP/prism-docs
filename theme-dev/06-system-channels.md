# 06. 系统通道规范（System Channels）

> **适用对象**：需要替换系统图标、桌面图标、提示音、触感、QS 顶栏图、屏下指纹图标、锁屏组件、音量面板或电源菜单的主题开发者。

---

## 1. 通道总览与当前支持状态

Prism 通过版本化的系统通道（`system.*.v1`）将 `.prism` 包内的资源发布到系统各组件。

| 通道标识 | 作用范围 | 当前状态 | 对应暂存产物（`/data/system/prism/active/`） |
|---|---|---|---|
| `system.icons.v1` | 系统 UI 图标 + 桌面应用图标 | **已可用** | `icons/system_map.json`、`icons/launcher_map.json` |
| `system.audio.v1` | 系统点击、锁屏、充电等提示音 | **已可用** | `audio/effects.json` |
| `system.haptics.v1` | 滑块与交互触感反馈 | **已可用** | `haptics.json` |
| `system.qs_header.v1` | 快速设置（QS）顶栏背景图（分时段） | **已可用** | `qs_header/config.json` |
| `system.udfps.v1` | 屏下指纹图标与光效配置 | **部分可用**（注1） | `udfps/config.json` |
| `system.lockscreen.v1` | 锁屏时钟样式与微件宿主配置 | **已可用** | 锁屏配置桥接 |
| `system.motion.v1` | PixelMotion 动效原语 | **已可用** | `motion.json`（见 [`05-motion-and-pixelmotion.md`](./05-motion-and-pixelmotion.md)） |
| 音量面板 / 电源菜单 / 玻璃 | 音量条风格、电源菜单布局、全局材质 | **已可用** | `volume_panel.json`、`power_menu.json`、`glass.json` |
| `system.wallpaper.v1` | 静态/景深壁纸通道 | **预留未接入** | 暂无框架侧消费者 |
| `system.font.v1` | 系统级全局字体替换 | **预留未接入** | 暂无框架侧消费者（应用内字体见 `02`） |

> **注 1**：在采用 HBM 叠加层路径的机型（如 `cerro`）上，UDFPS 图标目前处于休眠状态，待锁屏 affordance 接线完成后生效。

---

## 2. `system.icons.v1`：系统图标与桌面图标包

### 硬性限制
- 图标包 ZIP 总条目数 `<= 2048`。
- `system_map` 与 `launcher_map` 各自最多 `512` 条映射。
- 图片格式**仅支持 PNG / WebP**（禁止 XML VectorDrawable 与 SVG，防止系统进程解析异常）。
- 单张图片 `<= 4 MiB`；包含系统图标集时，整个 `.prism` 包上限放宽至 `32 MiB`。

### 映射规则与常见坑
- **文件命名必须扁平**：发布器在复制资源时会剥离目录前缀（只保留 basename），因此 `launcher_map.json` 与 `system_map.json` 中引用的值必须是**裸文件名**（如 `"ic_dialer.webp"`），不要写 `"icons/ic_dialer.webp"`。
- **应用内矢量图标字体**（如 Settings/Prism 内置图标）不走 `system.icons.v1`，而是走 `tokens.json` 的 `iconFont` + `iconMap`（最多 `512` 项，十六进制码点 `<= 0x10FFFF`，详见 [`02-tokens-colors-fonts-text.md`](./02-tokens-colors-fonts-text.md)）。

---

## 3. `system.audio.v1`：系统提示音

系统侧通过 `PrismAudioEffects` 与 `SoundEffectsHelper` 读取 `audio/effects.json`，支持覆盖 **10 个标准 FX 键**（如点击、返回、锁屏、解锁、键盘按键等）：

- 推荐使用短促、无尾部静音的 `.ogg` 或 `.wav` 音频。
- 系统侧对 `THEME_CHANGED` 广播做了 **5 秒节流**，连续切换主题时提示音刷新可能有最多 5 秒延迟，属正常行为。

---

## 4. `system.haptics.v1`：触感反馈

由 `PrismHaptics` 与 `SliderHapticFeedbackProvider` 消费 `haptics.json`，用于调节音量条、亮度条等滑块及系统控件的震动强度、离散步进感与波形风格。若希望保留系统默认马达调校，可省略该通道。

---

## 5. `system.qs_header.v1`：快速设置分时段顶栏图

`PrismQsHeader` 与 `ShadeHeaderController` 支持按本地时间自动切换 **4 个时段** 的顶栏背景图：

| 时段 Key | 时间区间（24 小时制） |
|---|---|
| `morning` | `06:00` – `11:59` |
| `afternoon` | `12:00` – `17:59` |
| `evening` | `18:00` – `21:59` |
| `night` | `22:00` – `05:59` |

建议提供宽屏高对比度或顶部略暗的图片，确保状态栏时间与图标清晰可读。

---

## 6. 音量面板与电源菜单外观

### 音量面板（`volume_panel.json`）
支持在 **5 种内置布局风格** 间切换，同时完整保留应用独立音量滑块（`VolumeDialogSliderType.App`）：
- `DEFAULT`
- `EXPANDABLE`
- `ONE_UI`
- `MYUI`
- `COLOR_OS`

### 电源菜单（`power_menu.json`）
由 `AuroraPowerMenuComposeDialog` 渲染为 Compose 网格布局（零 `lineage-sdk` 依赖），主题可配置卡片圆角、网格列数、背景材质（配合 `glass.json`）及按钮配色令牌。
