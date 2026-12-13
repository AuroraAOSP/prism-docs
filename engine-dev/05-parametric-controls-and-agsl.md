# 05. 参数化控件、AGSL 表面与渲染管线

> **适用场景**：扩展 `aurora_prism_core`（`external/aurora-prism-engine/prism-core`）中的控件原语、着色器表面、色彩引擎或拓扑渲染器。

---

## 1. `prism-core` 核心组件分工

| 文件 | 核心职责 |
|---|---|
| `Archetype.kt` | 定义页面与容器的拓扑模型（列表、网格、磁贴、分组卡片、底栏/顶栏布局） |
| `ParametricControls.kt` | 参数化基础控件库（开关、滑块、按钮、卡片、单选/复选），由主题参数驱动几何与动效 |
| `PrismShaderSurface.kt` | 封装 Android `RuntimeShader`（AGSL），负责 uniform 绑定、编译缓存与安全回退 |
| `RecipeSurface.kt` | 组合多层材质配方（底色 + 玻璃模糊 + 噪点 + 高光描边 + AGSL 叠加） |
| `SemanticRenderer.kt` | 将抽象语义节点树（如来自 Compose Settings 兼容层的捕获结果）按 `Archetype` 渲染为具体 UI |
| `PrismTheme.kt` / `PrismMd3eTheme.kt` | 提供 `PrismTheme` CompositionLocal 与官方 MD3 Expressive 基准主题实现 |
| `PrismIcons.kt` | 矢量图标字体（`iconFont` + `iconMap`）解码与 Compose 渲染封装 |
| `PrismColorPolicy.kt` + `colorutil/*` | 基于 `Cam`、`CamUtils`、`Frame`、`HctSolver` 实现 HCT 色彩空间求解、对比度校验与动态取色融合 |

---

## 2. AGSL 着色器管线安全边界

在 `PrismShaderSurface.kt` 与 `PackContract.kt` 中，AGSL 执行受以下双重保护：

1. **打包/加载期校验**：
   - 路径严格匹配正则 `shaders/([a-z0-9_-]{1,48})\.agsl`。
   - 单文件体积 `<= 32 KiB`，必须为合法 UTF-8 且不含空字节（`\0`）。
2. **运行时容错**：
   - `RuntimeShader` 编译按 `(shaderId, contentHash)` 缓存，避免每帧重编译。
   - 若设备 GPU 驱动不支持或编译抛出 `IllegalArgumentException`，立即记录一次告警并降级到 `RecipeSurface` 的纯色/标准模糊后备层，不中断 Compose 组合。

---

## 3. 参数化控件扩展规范

当需要在 `ParametricControls.kt` 中新增一个参数化控件（例如新的分段选择器或环形进度条）时：

1. **参数驱动而非硬编码样式**：圆角、描边宽度、按压缩放比、轨道高度应优先从 `PrismTheme` 令牌与 `Archetype` 读取，确保所有已有 `.prism` 主题无需修改即可获得协调外观。
2. **触感与动效联动**：交互态切换统一复用 `motion.json` 暴露的弹簧参数，不写死固定 `tween(300)`。
3. **语义化无障碍**：保留标准 `Modifier.semantics`（role、stateDescription、contentDescription），确保 TalkBack 与 UI Automator 在非 MD3E 拓扑下仍可正常识别控件。
4. **对比度兜底**：所有文本与前景图标颜色在绑定前应通过 `PrismColorPolicy` / `HctSolver` 检查可读性，防止低对比度主题导致文字不可见。
