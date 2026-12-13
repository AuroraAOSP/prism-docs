# Prism 主题开发者文档（Theme Developer Guide）

> **适用对象**：制作 `.prism` 主题包的设计师、主题作者以及辅助生成主题包的 AI。  
> **核心理念**：`.prism` 包不只是换皮，而是通过**声明式 JSON + 静态资源 + 沙盒 AGSL 着色器 + 表达式动效**定义一整套视觉与物理交互气质，**无需编写任何可执行代码**。

---

## 模块目录（按需读取）

| 编号 | 文档 | 何时读取 |
|---|---|---|
| 01 | [`01-pack-structure-and-manifest.md`](01-pack-structure-and-manifest.md) | 了解 `.prism` ZIP 目录结构、`manifest.json`、能力声明、资源哈希与体积硬限制 |
| 02 | [`02-tokens-colors-fonts-text.md`](02-tokens-colors-fonts-text.md) | 配置 `tokens.json`：MD3E 48 色板、Monet/Seed/Oled/Exact、自定义字体、`iconFont`/`iconMap`、全局正则文本管道 |
| 03 | [`03-archetype-layout-and-controls.md`](03-archetype-layout-and-controls.md) | 配置 `archetype.json`：壳/集合拓扑、Slot 槽位树、`controlRecipe` 全参数化控件、单应用覆写 `apps/<pkg>/` |
| 04 | [`04-shaders-and-glass.md`](04-shaders-and-glass.md) | 编写 `shaders/<name>.agsl` 像素着色器与 `glass.json` 液态玻璃光学参数 |
| 05 | [`05-motion-and-pixelmotion.md`](05-motion-and-pixelmotion.md) | 配置 `motion.json`（MotionVm 表达式）与 `system/motion.json`（PixelMotionSuite 物理动效/Dock/AOD/启动页） |
| 06 | [`06-system-channels.md`](06-system-channels.md) | 配置系统通道：全局图标、音效、触感、QS 顶栏、UDFPS、锁屏、音量面板、电源菜单 |
| 07 | [`07-properties-packaging-and-debug.md`](07-properties-packaging-and-debug.md) | 配置 `properties.json` 编辑器可调属性、打包校验、Studio 导入与安全模式排错 |
| 08 | [`08-statusbar-customization.md`](08-statusbar-customization.md) | 配置 `system/statusbar.json`（`system.statusbar.v1`）：3 区槽位拓扑、挖孔避让、参数化电池/信号/Wi-Fi 几何 |

---

## 硬性安全与体积红线速查

- **包格式**：未加密标准 ZIP，后缀 `.prism`，拒绝路径穿越（`..`）、重复键、可执行文件及 XML/SVG 图标。
- **体积上限**：单 JSON ≤ `128 KiB`；单 AGSL 着色器 ≤ `32 KiB`；单静态资源 ≤ `4 MiB`（单字体 ≤ `16 MiB`）；整包上限 `24 MiB`（含系统图标库/字体时扩展至 `32 MiB`）。
- **回退保障**：任何缺失字段自动回退默认值；着色器或未知必需能力失败时自动回退 MD3E 基线，绝不导致系统崩溃。
- **参考范例**：树内 `prism-studio/themes/md3-expressive/`、`win10-metro/`、`hyperos-miuix/`，以及状态栏极限范例 `aurora-patches/patches/uwu/prism-statusbar/themes/`（Smartisan OS / Windows 10 Mobile）。
