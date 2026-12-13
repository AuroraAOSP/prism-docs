# 03 · `archetype.json`：拓扑布局、参数化控件与单应用覆写

> **何时读取**：设计新的壳层导航拓扑、卡片/列表/磁贴容器、全参数化控件（`controlRecipe`）或为特定 App 做定向覆写时。

---

## 1. 拓扑核心字段（Shell / Collection / Overlays）

`archetype.json` 决定了宿主页面以什么形态呈现：

```json
{
  "shell": "floating_capsule",
  "collection": "grouped_cards",
  "controls": "expressive",
  "overlays": "expressive",
  "shaders": {
    "surface": null,
    "capsule": "hyper_sheen"
  }
}
```

| 字段 | 常用值 | 效果说明 |
|---|---|---|
| `shell` | `floating_capsule` / `bottom_bar` / `panorama_pivot` | 悬浮胶囊底栏 / 标准底栏 / Win10 Mobile 横向大标题枢轴 |
| `collection` | `grouped_cards` / `vertical_list` / `tile_grid` | MD3E 分组圆角卡片 / 极简垂直列表 / 磁贴网格（读取 `LiveTileMeta` 跨度） |
| `controls` | `expressive` / `angular_flat` / `hyper_smooth` | 内置控件预设（当未显式写 `controlRecipe` 时作为默认配方） |
| `overlays` | `expressive` / `full_bleed_band` | 弹窗与底部面板风格 |

> **关键约束**：每个 `NodeKind`（`Action` / `Toggle` / `Slider` / `Choice` / `Metric`）都可以定义槽位树，`Slider` 与 `Choice` 必须保留 `@control` 槽位。

---

## 2. 全参数化控件配方（`controlRecipe`）

为了让任意全新 OS 风格无需改引擎代码就能实现，可在 `archetype.json` 中显式声明 `controlRecipe`，覆盖 `switch`、`slider`、`choice` 的全部几何与物理交互参数：

```json
{
  "controlRecipe": {
    "switch": {
      "trackWidthDp": 52,
      "trackHeightDp": 32,
      "cornerRadiusDp": 16,
      "thumbSizeDp": 24,
      "pressedThumbStretch": 1.25,
      "borderWidthDp": 2,
      "showIcons": true
    },
    "slider": {
      "trackHeightDp": 16,
      "cornerRadiusDp": 8,
      "thumbWidthDp": 4,
      "thumbHeightDp": 28
    },
    "choice": {
      "style": "pill_segment",
      "cornerRadiusDp": 16,
      "borderWidthDp": 1
    }
  }
}
```

- 省略 `controlRecipe` 或其中任意子段时，自动按 `controls` 字段对应的内置预设（`Expressive` / `AngularFlat` / `HyperSmooth`）补齐。
- 实际范例可对照：
  - `md3-expressive`：大圆角 MD3E 开关与胶囊滑块
  - `win10-metro`：0dp 直角边框开关与细轨滑块
  - `hyperos-miuix`：弹性按压拉伸拇指 + 粗胶囊滑块

---

## 3. 单应用定向覆写（`apps/<packageName>/`）

不同应用往往适合不同的拓扑（例如全局使用 Win10 Mobile 列表风格，但让 `org.prismengine.studio` 保留磁贴网格）：

```text
apps/
└── org.prismengine.studio/
    ├── archetype.json   # 仅覆写拓扑，motion/tokens 自动继承全局层
    └── tokens.json      # 可选：仅覆写此应用的色板或文本规则
```

- 可只放 `archetype.json`、`motion.json`、`tokens.json` 中的任意 1–3 个文件，未提供的文件 100% 继承根目录全局层。
- `<packageName>` 必须符合标准 Android 包名规范，任何路径穿越或未知文件名在加载期直接拒绝。
