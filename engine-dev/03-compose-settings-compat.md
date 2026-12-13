# 03. Compose 设置兼容层与 FreeFlow 首页架构

> **适用场景**：维护或扩展 `uwu-sdk`、`SettingsLib/Spa`、`packages/apps/Settings` 的 Compose UI Prism 主题适配与 FreeFlow 首页。

---

## 1. 设计目标：语义捕获 + 拓扑投影

在 AOSP 中，系统设置同时存在传统 `PreferenceFragment`、`SettingsLib/Spa` Compose 页面以及 `uwuCompose` 自定义页面。为了在不重写所有业务页面的前提下让不同 `.prism` 拓扑（如 MD3E、Win10 Metro、HyperOS）接管设置外观，Prism 实现了三层语义捕获兼容层：

1. **MD3E 拓扑直通**：当当前激活主题为标准 MD3E 风格时，保留原生或 FreeFlow Compose 渲染路径，仅注入配色/字体/材质。
2. **非 MD3E 拓扑投影**：当激活主题声明了异构拓扑（如 Metro 磁贴或定制布局）时，各层 Scaffold 拦截并收集页面语义节点，委托给 `PrismHost` / `SemanticRenderer` 重新排版渲染。

---

## 2. 三层兼容实现对照

### (1) `platform_uwu-sdk`（`uwuCompose` 层）
- **`LocalPrismSettingsCollector`**：通过 CompositionLocal 向下游设置项分发语义收集器。
- **`tryDelegateSettingsScaffoldToPrism`**：在 Scaffold 入口判断是否应由 Prism 拓扑接管渲染；若接管则进入收集-投影管线，否则走原有 Compose 布局。
- **`PrismSemanticCaptureBox`**：包裹子树并捕获标题、摘要、图标、开关状态与点击回调，转换为 Prism 语义模型。

### (2) `platform_frameworks_base`（`SettingsLib/Spa` 层）
- **`LocalPrismSpaCollector`**：为 Spa 体系提供对等的 CompositionLocal 语义收集通道。
- **`tryDelegateSpaScaffoldToPrism`**：统一拦截 Spa 的 **`SettingsScaffold`** 与 **`SearchScaffold`**。
- **全量 Spa 控件覆盖**：覆盖所有 Spa Preference 组件（`Preference`、`SwitchPreference`、`TwoTargetSwitchPreference`、`ListPreference`、`RadioPreferences`、`SliderPreference` 等）以及 **`Footer`**，确保系统自带的 Spa 二级设置页自动获得 Prism 主题支持。

### (3) `platform_packages_apps_Settings`（Settings 宿主与 FreeFlow 首页）
- **`PrismPreferenceScreenBridge`**：桥接传统 XML/PreferenceScreen 设置页与 Prism 渲染体系。
- **`AuroraFreeFlowHomepage`**：参考 MistOS 风格打造的全新 Compose 设置首页，内置 **4-Tab 悬浮底栏（Bottom Bar）**，将设置项按逻辑分区组织。
- **`PrismTopLevelHomepageHost`**：在非 MD3E 拓扑下，将首页的 **4 个 `PrismSection`** 投影至 `PrismHost`，实现首页级拓扑变形（例如切换为磁贴或分组卡片列表）。

---

## 3. 紧急回退开关（Fallback）

若在开发或真机测试中需要临时关闭 FreeFlow 首页、回退到原生设置首页，无需重新刷机，直接设置 Secure 开关即可：

```bash
# 关闭 FreeFlow 首页（回退传统首页）
adb shell settings put secure aurora_settings_freeflow_enabled 0

# 重新启用 FreeFlow 首页
adb shell settings put secure aurora_settings_freeflow_enabled 1
```

---

## 4. 新增 Compose 设置页的接入规范

1. **优先使用 `SettingsLib/Spa` 或 `uwuCompose` 标准组件**：不要自己手写独立的 `Scaffold` + `LazyColumn` 列表项，否则会绕过 `LocalPrismSpaCollector` / `LocalPrismSettingsCollector`。
2. **保证回调纯净**：在语义捕获路径中，控件的 `onClick` / `onCheckedChange` 会被收集后交由 Prism 渲染节点调用，切勿在 Composable 组合期直接执行副作用。
3. **验证双拓扑**：任何设置页改动都应至少在 `md3-expressive.prism` 与 `win10-metro.prism` 两种拓扑下各验证一次，确认没有遗漏收集或双份渲染。
