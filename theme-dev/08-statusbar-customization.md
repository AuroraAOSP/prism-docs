# 08. 状态栏高度自定义（`system.statusbar.v1`）

> **能力标识**：`system.statusbar.v1`（在 `manifest.json` 的 `capabilities` 中声明）  
> **通道路径**：`system/statusbar.json`（暂存路径 `/data/system/prism/active/system/statusbar.json`）  
> **设计原则**：与 Prism 引擎一脉相承——**零硬编码主题分支**。Smartisan OS、Windows 10 Mobile、iOS、MIUI 等任意风格均通过正交的**表面材质、三区槽位拓扑、时钟排版与参数化矢量图标几何**组合声明。

---

## 1. 顶层结构

```json
{
  "schemaVersion": 1,
  "enabled": true,
  "surface": { ... },
  "layout": { ... },
  "clock": { ... },
  "battery": { ... },
  "signal": { ... },
  "wifi": { ... },
  "carrier": { ... },
  "networkTraffic": { ... },
  "notifications": { ... }
}
```

---

## 2. 各区块字段规范

### 2.1 `surface`（状态栏高度、边距、背景与分割线）
| 字段 | 类型 / 范围 | 说明 |
|---|---|---|
| `heightDp` | `18..56`（默认原生） | 状态栏物理高度 |
| `paddingStartDp` / `paddingEndDp` / `paddingTopDp` / `paddingBottomDp` | `0..32` | 四周内边距 |
| `mode` | `"transparent"` / `"solid"` / `"gradient"` / `"glass"` | 背景模式 |
| `backgroundDark` / `backgroundLight` | `#AARRGGBB` | 深/浅色起始背景色 |
| `gradientEndDark` / `gradientEndLight` | `#AARRGGBB`（可选） | `mode="gradient"` 时的底部渐变色 |
| `bottomBorderWidthDp` | `0..4` | 底部分割线宽度（如 Smartisan OS `0.5dp`） |
| `bottomBorderColorDark` / `bottomBorderColorLight` | `#AARRGGBB` | 底部分割线颜色 |

### 2.2 `layout`（三区槽位拓扑与居中挖孔避让）
可用槽位标识：`clock`、`carrier`、`notifications`、`network_traffic`、`system_icons`、`battery`。

| 字段 | 类型 / 范围 | 说明 |
|---|---|---|
| `startSlots` / `centerSlots` / `endSlots` | `string[]` | 左/中/右三区顺序；同一槽位不得重复出现。将 `system_icons` 与 `battery` 分置不同区时，SystemUI 自动将 `statusIcons`（信号/Wi-Fi）与电池视图分离重排 |
| `itemSpacingDp` | `0..16` | 同区内相邻槽位间距 |
| `iconSizeDp` | `10..24` | 图标基线高度 |
| `cutoutPolicy` | `"shift_start"` / `"shift_end"` / `"allow_overlap"` | 存在居中挖孔/刘海且 `centerSlots` 非空时的自动避让策略 |

### 2.3 `clock`（时钟排版与胶囊）
- `enabled`、`textSizeSp`（`8..24`）、`fontWeight`（`100..900`）、`letterSpacingEm`（`-0.1..0.2`）、`tabularNums`（`tnum` 等宽数字防抖动）、`casing`（`"none"` / `"uppercase"`）、`amPmStyle`（`"hidden"` / `"small"` / `"normal"`）、`showSeconds`
- 胶囊样式（可选）：`chipBackgroundColor`、`chipBorderColor`、`chipBorderWidthDp`、`chipCornerRadiusDp`、`chipPaddingHorizontalDp`、`chipPaddingVerticalDp`

### 2.4 `battery`（参数化 Compose Canvas 电池）
| 字段 | 可选值 / 范围 | 说明 |
|---|---|---|
| `style` | `"native"` / `"horizontal"` / `"vertical"` / `"circle"` / `"ring"` / `"pill"` / `"text_only"` / `"hidden"` | 设为 `"native"` 回退 AOSP 原生 `UnifiedBattery` |
| `widthDp` / `heightDp` | `10..48` / `6..28` | 外框尺寸 |
| `cornerRadiusDp` | `0..16` | 圆角半径；设为 `0.0` 即纯直角 Metro/Win10M 电池 |
| `strokeWidthDp` / `fillInsetDp` | `0.5..3.0` / `0..4.0` | 边框线宽与内缩间隙 |
| `capPosition` / `capWidthDp` / `capHeightFraction` / `capCornerRadiusDp` | `"end"` / `"top"` / `"none"` | 正极帽方位与圆角 |
| `fillStyle` | `"solid"` / `"segmented"` | 连续填充或分段块填充 |
| `percentMode` | `"hidden"` / `"inside"` / `"start"` / `"end"` | 电量百分比位置（Win10M 收起态为 `"hidden"`，Smartisan OS 为 `"start"`） |
| `chargingGlyph` | `"bolt_inside"` / `"plug_inside"` / `"bolt_outside"` / `"none"` | 充电图标（Smartisan OS 为闪电 `bolt_inside`，Win10M 为横向插头 `plug_inside`） |
| `lowThreshold` / `lowColor` / `chargingColor` / `powerSaveColor` | `1..30` / `#RRGGBB` | 低电量、充电与省电颜色 |

### 2.5 `signal` & `wifi`（参数化信号与 Wi-Fi Drawable）
- **`signal`**：`style`（`"native"` / `"bars"` / `"dots"` / `"wedge"`）、`barCount`（`3..6`）、`barWidthDp`、`barGapDp`、`heightDp`、`cornerRadiusDp`（`0.0` 为直角柱）、`minHeightFraction`、`inactiveStyle`（`"dimmed"` / `"outlined"` / `"dot_baseline"` / `"hidden"`）、`inactiveAlpha`、`ratPosition`（`"end"` / `"top_start"` / `"hidden"`）、`ratTextSizeSp`。
- **`wifi`**：`style`（`"native"` / `"arcs"` / `"sector"`）、`arcCount`（`3..5`）、`sizeDp`、`strokeWidthDp`、`arcGapDp`、`cornerCap`（`"round"` / `"butt"`）、`inactiveAlpha`。

### 2.6 `carrier` / `networkTraffic` / `notifications`
- `carrier`：`enabled`、`textSizeSp`、`fontWeight`、`maxWidthDp`、`customText`（可选）
- `networkTraffic`：`enabled`、`layout`（`"single_line"` / `"stacked"`）、`textSizeSp`、`showArrows`
- `notifications`：`maxVisibleIcons`（`0..8`）、`iconSizeDp`、`iconSpacingDp`、`monochromeTint`、`overflowStyle`（`"dot"` / `"count"` / `"none"`）

---

## 3. 极限范例对照

| 维度 | Smartisan OS (`smartisan-os-statusbar`) | Windows 10 Mobile (`win10-mobile-statusbar`) |
|---|---|---|
| 表面 | `28dp` 渐变 + `0.5dp` 底部细分割线 | `24dp` 纯黑/纯白哑光，无分割线 |
| 槽位拓扑 | 左 `[carrier, notifications]` · 中 `[clock]` · 右 `[network_traffic, system_icons, battery]` | 左 `[system_icons, notifications]` · 中 `[]` · 右 `[battery, clock]` |
| 居中挖孔 | `shift_start` 自动左移时钟 | 中区为空，天然免疫挖孔 |
| 信号 / Wi-Fi | 5 圆点（空心 `outlined`）+ 3 弧 `round` 端点 | 5 格 `0dp` 直角阶梯柱 + 4 弧 `butt` 平头端点 |
| 电池 | `2.6dp` 圆角 + 左侧百分比 + 绿色充电 + `bolt_inside` | `0dp` 直角 + `percentMode: hidden` + `plug_inside` 插头 |

---

## 4. 安全回退机制

当 `system/statusbar.json` 不存在、JSON 解析失败、字段越界或 `/data/system/prism/safe_mode.flag` 存在时，SystemUI 中的 `PrismStatusBarController`、`PrismParametricBattery`、`MobileIconBinder` 与 `WifiViewBinder` 会立即完整恢复 AOSP 原生布局与 Drawable，不留任何残留状态。
