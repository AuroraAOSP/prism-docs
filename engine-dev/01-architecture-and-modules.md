# 01. 整体架构与源码模块布局

> **适用场景**：定位代码位置、确认 Soong 构建依赖、理解 Prism 从主题包解析到系统级渲染的分层边界。

---

## 1. 分层架构总览

Prism 引擎在 AuroraAOSP 中分为四个职责清晰的层次：

1. **核心渲染与主题模型层（`prism-core`）**：纯渲染原语、颜色策略（HCT/CAM）、拓扑模型（Archetype）、参数化控件、AGSL 表面与语义渲染器。
2. **运行时与契约校验层（`prism-runtime`）**：`.prism` ZIP 读写、包大小与安全校验、系统通道契约定义与主题发布模型。
3. **用户态管理与桥接层（`aurora-prism-studio`）**：Prism Studio 应用、面向系统的特权发布桥（`prism-system-bridge`）、旧主题导入器与内置范例包。
4. **AOSP 消费者与兼容层**：Framework（`ResourcesImpl`、`SoundEffectsHelper`）、SystemUI（QS/UDFPS/锁屏/音量/电源/触感）、Launcher（图标/PixelMotion）、`uwu-sdk` & `SettingsLib/Spa` & `Settings`（Compose UI 兼容层）。

---

## 2. 仓库目录与 Soong 模块对照表

| 源码路径 | Soong 目标名 | 核心职责与关键文件 |
|---|---|---|
| `external/aurora-prism-engine/prism-core` | `aurora_prism_core` | `Archetype.kt`、`ParametricControls.kt`、`PrismShaderSurface.kt`、`SemanticRenderer.kt`、`RecipeSurface.kt`、`PrismMd3eTheme.kt`、`PrismTheme.kt`、`PrismIcons.kt`、`PrismColorPolicy.kt`、`colorutil/{Cam,CamUtils,Frame,HctSolver}.kt` |
| `external/aurora-prism-engine/prism-runtime` | `aurora_prism_runtime` | `PackIo.kt`、`PackContract.kt`、`SystemContracts.kt`、`SystemIconSetImporter.kt`、`PrismThemePublication` |
| `external/aurora-prism-studio/prism-studio` | Prism Studio APK | 主题商店/本地导入、实时参数预览、安全模式开关 |
| `external/aurora-prism-studio/prism-system-bridge` | 系统桥接模块 | 负责将校验后的 `.prism` 解包并原子发布到 `/data/system/prism/` |
| `external/aurora-prism-studio/prism-importers-legacy` | 旧格式导入器 | 兼容第三方/旧版主题格式转换为 `.prism` |
| `external/aurora-prism-studio/bundled-themes` | 内置主题资产 | `md3-expressive.prism`、`win10-metro.prism`、`hyperos-miuix.prism` |

---

## 3. 关键跨仓库依赖关系

```text
.prism ZIP
   │
   ▼  (PackIo / PackContract 校验)
aurora_prism_runtime  ──►  prism-system-bridge  ──►  /data/system/prism/active/
                                                          │
        ┌─────────────────────┬───────────────────────────┼────────────────────┐
        ▼                     ▼                           ▼                    ▼
  frameworks/base         SystemUI                    Launcher          Settings / uwu-sdk
  (图标/音效/Spa)     (QS/UDFPS/锁屏/音量/电源/触感)    (图标/PixelMotion)   (Compose 兼容层)
```

---

## 4. 模块解耦原则

- **`prism-core` 零系统权限依赖**：`prism-core` 仅依赖 Jetpack Compose 与基础 Android API，不直接读写 `/data/system/prism/`，也不依赖隐藏 Framework API，保证可被普通应用与系统应用共同静态链接。
- **`prism-runtime` 集中维护所有校验红线**：包体积上限、AGSL 正则路径、MotionVm 指令数、ReDoS 检查、图标映射上限全部收敛在 `PackContract.kt` 与 `SystemContracts.kt`，消费者侧只需做轻量防呆检查。
- **零第三方 ROM SDK 耦合**：所有 Prism 系统 UI 组件（如 `AuroraPowerMenuComposeDialog`）严禁引入 `lineage-sdk` 等外部耦合依赖。
