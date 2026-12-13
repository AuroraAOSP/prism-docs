# 02 · `tokens.json`：配色、字体、图标字体与文本管道

> **何时读取**：调整色板、莫奈取色、深浅色覆写、自定义字体、图标字体映射或全局文本正则修饰时。

---

## 1. 官方 M3E 配色模式（`palette`）

Prism 使用移植自 Compose Material 3 的官方 HCT/CAM16 算法生成全部 **48 个 M3E 颜色角色**（含 `surfaceContainer*` 与 `*Fixed`），深浅色两套角色独立求解。

| `palette` 值 | 行为 | 适用场景 |
|---|---|---|
| `"Dynamic"` | 使用系统 Monet 壁纸动态取色（Android 12+）；受用户“跟随系统配色”开关约束 | 现代 MD3E / 随壁纸变化主题 |
| `"Baseline"` | 官方 Compose M3E 基线紫（浅 `#6750A4` / 深 `#D0BCFF`） | 纯净默认风格 |
| `"Seed"` | 按 `"seed": "#RRGGBB"` 用官方 tonal spot 生成 48 角色 | 品牌色主题 |
| `"Oled"` | `Seed` 色调表 + 纯黑中性面 | 极黑省电主题 |
| `"Exact"` | `Seed` + 种子色**原样作为 `primary`**（不降饱和度），`onPrimary` 自动按亮度选深/浅 | Win10 Metro 等高饱和强调色风格 |

### 显式角色覆写（`roles` / `darkRoles`）

可在 `tokens.json` 中分别覆盖浅色 `roles` 与深色 `darkRoles`（支持 48 个角色名），且不会破坏 `Dynamic` 的其余 Monet 角色：

```json
{
  "palette": "Seed",
  "seed": "#0078D7",
  "roles": {
    "surface": "#FFFFFF",
    "primary": "#0078D7"
  },
  "darkRoles": {
    "surface": "#000000",
    "primary": "#38A1FF"
  }
}
```

> **配色优先级**：主题包显式配色（`palette != Dynamic` 或写了 `roles`/`darkRoles`） > 用户开关（`PRISM_FOLLOW_SYSTEM_COLORS`） > 壁纸 Monet。

---

## 2. 字体与尺寸 Token

- `font` / `displayFont`：可填系统通用族名或包内资源路径 `"resources/<sha256>.ttf"`。引擎会自动同步覆写全部 30 个 M3E 文字样式（含 15 个 `*Emphasized`）。
- 布局尺寸单位为 `dp`，章节标题字号单位为 `sp`；卡片分组间距 `gap`（如 MD3E 默认 `gap: 2`）。
- `label` 留空时自动显示当前宿主应用名称。

---

## 3. UI 图标字体（`iconFont` + `iconMap`）

主题包可自带任意图标字体替换 Prism 界面中的语义图标（覆盖语义 Slot、底栏、悬浮胶囊、命令菜单）：

```json
{
  "iconFont": "resources/<sha256>.ttf",
  "iconMap": {
    "◇": "e40a",
    "palette": "e40a",
    "≡": "e429",
    "tune": "e429",
    "⌕": "e8b6",
    "search": "e8b6"
  }
}
```

- **校验约束**：`iconFont` 指向的字体必须真实存在于 `resources/`；`iconMap` 最多 512 项，键长 1–64 且不含空白，值为 1–6 位十六进制 Unicode 码位（`≤ 0x10FFFF`）。
- **回退策略**：通过 `Typeface.CustomFallbackBuilder` 保留 `sans-serif` 回退；未命中时回退原有文本字形，语义名在无字体时不渲染（不会把英文单词画进界面）。

---

## 4. 全局正则文本变换管道（`text`）

可选 `text` 区块允许主题包对界面文字做统一大小写或正则修饰（例如统一小写 Metro 标题、批量术语替换或二次元语气后缀）：

```json
{
  "text": {
    "defaultCase": "none",
    "scopeCases": {
      "Section": "lowercase",
      "AppTitle": "uppercase"
    },
    "rules": [
      {
        "pattern": "(.+)$",
        "replacement": "$1 喵～",
        "scope": "Title",
        "ignoreCase": false
      }
    ]
  }
}
```

- **可用 `scope`**：`All`、`AppTitle`、`Section`、`Heading`、`Title`、`Subtitle`、`Value`、`Button`。
- **安全限制**：最多 32 条规则；支持 `$0`/`$1` 捕获组；加载期预编译并自动拦截嵌套量词回溯（ReDoS）正则。
