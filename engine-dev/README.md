# Prism 引擎与系统开发者文档（Engine & System Dev Guide）

> **面向读者**：Prism 引擎维护者、AOSP Framework / SystemUI / Launcher / Settings / SELinux 系统开发者，以及需要修改或排查底层代码的 AI Agent。
> **阅读策略**：**严禁一次性通读全部章节**。先看下方路由表，按当前任务只打开 1–2 个对应文件。

---

## 按任务路由表（AI / 开发者按需阅读）

| 你要做的事 | 只读这篇 |
|---|---|
| 了解源码仓库分布、Soong 模块名、核心 Kotlin 类职责 | [`01-architecture-and-modules.md`](./01-architecture-and-modules.md) |
| 排查 `/data/system/prism/` 原子发布、广播、安全模式、SELinux 拒绝 | [`02-staging-and-sepolicy.md`](./02-staging-and-sepolicy.md) |
| 维护 `uwuCompose` / `SettingsLib/Spa` / `Settings` Compose 兼容层与 FreeFlow 首页 | [`03-compose-settings-compat.md`](./03-compose-settings-compat.md) |
| 接入或调试系统通道消费者（图标、音效、触感、QS、UDFPS、锁屏、音量、电源、PixelMotion） | [`04-system-consumers-guide.md`](./04-system-consumers-guide.md) |
| 扩展参数化控件原语、AGSL 着色器管线、`SemanticRenderer` 或 MD3E 主题引擎 | [`05-parametric-controls-and-agsl.md`](./05-parametric-controls-and-agsl.md) |
| 查看当前未实现通道、已知限制（R8/API 坑）与后续开发路线 | [`06-roadmap-and-open-gaps.md`](./06-roadmap-and-open-gaps.md) |

---

## 核心不变量速查（修改代码前必看）

1. **上游镜像只读**：`aurora-patches/docs/prism-engine/` 为上游只读镜像，任何文档补充必须写在独立文档仓库 `AuroraAOSP/prism-docs` 或 `docs/features/`。
2. **Framework 隐藏 API 约束**：`PrismIconRegistry` 必须保持 `android.content.res` 包级私有（package-private），避免触发 `@FlaggedApi` / `UnflaggedApi` 编译检查失败。
3. **R8 / ProGuard 保留**：SystemUI 反射或动态引用的视图（如 `UdfpsKeyguardView`）必须在 `SystemUI/proguard.flags` 中显式 keep，并针对 product dex 验证未被裁剪。
4. **原子目录切换**：`/data/system/prism/` 严禁原地覆写 `active/`，必须先写入 `.active-N` 再原子替换并递增 `generation.txt`。
5. **安全模式优先**：所有系统消费者在读取通道配置前必须检查 `/data/system/prism/safe_mode.flag`，存在时立即回退 AOSP 默认行为。
