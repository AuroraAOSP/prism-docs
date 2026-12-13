# 09. 桌面极限自定义（`system.launcher.v1`）

> **能力标识**：`system.launcher.v1`（在 `manifest.json` 的 `capabilities` 中声明）  
> **通道路径**：`system/launcher.json`（暂存路径 `/data/system/prism/active/system/launcher.json`）  
> **设计原则**：零硬编码桌面主题分支。Smartisan OS 九/十二/二十宫格、毛玻璃壁纸模式、磁贴网格等全部通过正交的**宫格拓扑、材质背景、浮雕格线、无缝 Dock、感应光影、隔板橱窗文件夹与数字角标**原语声明。

---

## 1. 顶层结构

```json
{
  "schemaVersion": 1,
  "enabled": true,
  "grid": { ... },
  "backdrop": { ... },
  "cellFrame": { ... },
  "dock": { ... },
  "icons": { ... },
  "badge": { ... },
  "folder": { ... },
  "motion": { ... }
}
```

---

## 2. 八大正交原语说明

| 区块 | 核心参数 | 典型用途（以 Smartisan OS 桌面为例） |
|---|---|---|
| `grid` | `columns`、`rows`、`hotseatColumns`、`edgeToEdge`、`cellGapDp`、`pageIndicatorStyle`、`multiPlateOverview` | `3×4 + 3-Dock`（12 宫格）或 `4×5 + 4-Dock`（20 宫格），满屏贴边无外边距 |
| `backdrop` | `mode`（`wallpaper` / `frosted_wallpaper` / `solid` / `gradient` / `procedural_linen` / `procedural_wood`）、`blurRadiusDp`、`tintColor*`、`textureAlpha` | 蓝瓷布纹渐变底板，或 API 31+ `RenderEffect` 毛玻璃壁纸模糊 |
| `cellFrame` | `style`（`beveled_plate` / `flat_grid` / `card_tile`）、`dividerDarkColor`、`dividerHighlightColor`、`recessLighting`、`pressedOverlayColor` | 1px 暗槽 + 1px 亮边的拟物浮雕格线，格子中心微光与边缘微暗，按压态严格裁切在格内 |
| `dock` | `style`（`flush_plate` / `frosted_bar` / `floating_pill`）、`heightDp`、`hideQsb`、`showLabels`、`topDivider*` | 隐藏底部搜索栏，显示 Dock 文字（强迫症可关），顶部全宽浮雕分割线 |
| `icons` | `sizeDp`、`verticalBias`、`dropShadow`（含 `sensorTiltEnabled` 感应光影）、`label`（显隐/字号/投影） | 图标跟随重力传感器偏移投影，可一键隐藏桌面文字 |
| `badge` | `style`（`numbered_circle` / `dot`）、`backgroundColor`、`borderColor`、`borderWidthDp`、`sizeDp` | 锤子经典 `#D93829` 红底 + `1.6dp` 纯白外环 + 居中数字角标 |
| `folder` | `iconStyle`（`shelf_plaque` / `glass_square` / `circle`）、`plaqueBackgroundColor`、`shelfDividerColor`、`previewColumns` | 拟物陶瓷圆角橱窗文件夹 + 横向隔板线 |
| `motion` | `pageTransition`（`plate_slide` / `cube_3d` / `glass_depth`）、`springDamping`、`springStiffness` | 板块平滑翻页与物理阻尼 |

---

## 3. 安全回退机制

当 `system/launcher.json` 不存在、解析失败或存在 `/data/system/prism/safe_mode.flag` 时，`PrismLauncherTheme` 返回 `null`，`CellLayout`、`Hotseat`、`BubbleTextView` 与 `PreviewBackground` 自动无残留恢复 AOSP Launcher3 原生绘制。
