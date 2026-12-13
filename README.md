# AuroraAOSP Prism 引擎开发文档总导航

> **文档组织原则**：采用**双轨分类 + 单文件小颗粒度**结构，避免单篇巨型文档撑爆 AI 上下文窗口。无论是人类开发者还是 AI 助手，请**先看本页路由表，再按当前任务只读取对应的 1–2 篇子文档**。

---

## 两条独立文档线

| 文档集 | 面向读者 | 目录入口 | 涵盖内容 |
|---|---|---|---|
| **主题开发者文档** | `.prism` 主题包作者、设计师、AI 辅助做主题 | [`theme-dev/README.md`](theme-dev/README.md) | 包结构、配色与图标字体、拓扑与参数化控件、AGSL 着色器、玻璃与物理动效、系统通道、状态栏高度自定义、属性面板与打包调试 |
| **引擎与系统开发者文档** | Prism 引擎维护者、AOSP/Framework/SystemUI/Settings 开发者 | [`engine-dev/README.md`](engine-dev/README.md) | 引擎架构与模块划分、原子暂存与 SELinux/R8 规范、Compose 设置兼容层、新增系统消费端指南、控件/AGSL 引擎扩展、未完成项与验收清单 |

---

## AI 按需阅读路由表（防上下文爆炸）

| 当前任务 | 只读这些文件 |
|---|---|
| 从零创建一个 `.prism` 主题包 | `theme-dev/01-pack-structure-and-manifest.md` + `theme-dev/07-properties-packaging-and-debug.md` |
| 调整主题配色、Monet 取色、字体、图标字体或正则改字 | `theme-dev/02-tokens-colors-fonts-text.md` |
| 设计新 OS 风格拓扑、参数化开关/滑块或单应用定制 | `theme-dev/03-archetype-layout-and-controls.md` |
| 编写 `.agsl` 着色器或调整液态玻璃质感 | `theme-dev/04-shaders-and-glass.md` |
| 定制开合曲线、弹簧、PixelMotion 动效、Dock、AOD | `theme-dev/05-motion-and-pixelmotion.md` |
| 制作全局图标包、音效、触感、QS 顶栏、指纹、音量/电源菜单 | `theme-dev/06-system-channels.md` |
| 高度定制状态栏（布局槽位、电池/信号/Wi-Fi 参数化几何、挖孔避让） | `theme-dev/08-statusbar-customization.md` |
| 修改 `:prism-core` / `:prism-runtime` 或新增系统通道 | `engine-dev/01-architecture-and-modules.md` + `engine-dev/02-staging-and-sepolicy.md` |
| 在 Framework / SystemUI / Launcher 挂载新消费端 | `engine-dev/04-system-consumers-guide.md` + `engine-dev/02-staging-and-sepolicy.md` |
| 维护 Compose 设置兼容层（uwuCompose / Spa / FreeFlow） | `engine-dev/03-compose-settings-compat.md` |
| 扩展 `ControlRecipe` 参数化渲染器或 AGSL 运行时 | `engine-dev/05-parametric-controls-and-agsl.md` |
| 查看当前边界、空通道与真机验收待办 | `engine-dev/06-roadmap-and-open-gaps.md` |
