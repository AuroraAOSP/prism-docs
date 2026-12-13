# 06. 已知限制、未实现通道与演进路线

> **适用场景**：规划下一阶段开发任务、快速避坑已知技术债、或在向用户汇报能力边界时核对最新状态。

---

## 1. 当前预留但尚未接入框架消费者的通道

| 通道 | 现状说明 | 后续工作重点 |
|---|---|---|
| `system.wallpaper.v1` | 契约已预留，缺少框架侧消费者 | 接入 `WallpaperManager` 静态/动态壁纸应用管线，并补齐景深壁纸（Depth Wallpaper）Compose UI |
| `system.font.v1` | 契约已预留，缺少框架侧全局字体消费者 | 接入 `Typeface` / `FontManager` 系统级字体替换（目前仅支持应用内 `tokens.json` 字体与 `iconFont`） |

---

## 2. 已知设备与编译期坑点

1. **UDFPS 在 HBM 叠加层机型上休眠**：
   - 在 `cerro` 等采用 HBM 叠加层路径的机型上，`PrismUdfpsOverlayView` / `PrismUdfpsSection` 当前处于休眠状态，待锁屏 keyguard affordance 接线完成后方可生效。
2. **真机端到端回归待补齐**：
   - 多项最新特性（包括完整 Compose Settings 兼容层、FreeFlow 首页底栏、PixelMotion 接入及全通道联动）已完成源码集成与逻辑核对，仍需在目标真机刷机完成全量交互与性能回归验证。
3. **编译与混淆高危项（修改时务必复核）**：
   - `PrismIconRegistry` 必须维持 `android.content.res` 包级私有，防止触发 `@FlaggedApi` / `UnflaggedApi` 校验报错。
   - `SystemUI/proguard.flags` 必须保持 `UdfpsKeyguardView` 等动态引用类的 `-keep` 规则，每次大幅重构后应检查 product dex 确认未被 R8 裁剪。
   - `copyResource()` 会将资源路径裁剪为 basename，任何新增资源映射表均需遵守扁平文件名约定。

---

## 3. 近期演进路线（Roadmap）

- **P0 — 真机全链路验证**：在目标设备上验证 FreeFlow 首页、非 MD3E 拓扑（`win10-metro.prism` / `hyperos-miuix.prism`）在 Settings 与 Spa 二级页的完整表现，以及 PixelMotion 7 个原语的帧率与手感。
- **P1 — UDFPS HBM 路径接线**：打通 `cerro` 机型锁屏 affordance 到 `PrismUdfpsSection` 的绘制链路。
- **P1 — 景深壁纸与 `system.wallpaper.v1`**：实现景深壁纸 Compose UI 及壁纸通道消费者。
- **P2 — `system.font.v1` 系统级字体通道**：在满足 SELinux 与回退安全的前提下接入全局字体热切换。
- **P2 — 文档与代码同步维护**：每新增一个通道或核心原语，同步更新 `docs/prism-dev-docs/theme-dev/` 与 `engine-dev/` 中对应的单个小文件，保持单篇短小、AI 可按需单点读取。
