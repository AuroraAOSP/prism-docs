# 05. 动效引擎与 PixelMotion 集成

> **阅读前提**：需了解 `.prism` 包根目录结构（见 [`01-pack-structure-and-manifest.md`](./01-pack-structure-and-manifest.md)）。
> **适用对象**：需要自定义物理弹簧、过渡曲线、MotionVm 字节码或桌面/锁屏 PixelMotion 动效的主题开发者。

---

## 1. `motion.json` 职责与硬性限制

`motion.json` 定义主题的全局物理弹簧参数、曲线预设、以及面向系统动效管线（含 PixelMotion 套件）的可编程参数。

| 约束项 | 硬性上限 | 说明 |
|---|---|---|
| 单文件体积 | `<= 128 KiB` | 超过会被 `PackIo` 拒绝加载 |
| MotionVm 字节码长度 | `<= 64` 条指令 | 防止渲染线程卡顿或死循环 |
| 控制流限制 | **禁止循环**（无向后跳转） | 仅允许前向分支与线性数学运算 |
| 执行环境 | 确定性纯函数 | 不得依赖系统时间或外部 IO，仅读取归一化进度 `t ∈ [0, 1]` 与输入状态 |

---

## 2. 弹簧与基础过渡参数

Prism 动效体系以物理弹簧（Spring）为核心，主题可通过以下语义槽覆盖默认手感：

- **`spring.expressive`**：大跨度容器展开、弹窗入场、页面切换（允许轻微过冲，如 `dampingRatio: 0.72`、`stiffness: 380`）。
- **`spring.standard`**：普通控件按压、开关切换、列表项回弹（接近临界阻尼，如 `dampingRatio: 0.85`、`stiffness: 500`）。
- **`spring.snappy`**：微交互、图标按压、滑块吸附（高刚度低延迟，如 `dampingRatio: 0.90`、`stiffness: 900`）。
- **`durationScale`**：全局时长倍率（建议范围 `0.5`–`1.5`，设为 `0` 时退化为无动画）。

```json
{
  "version": 1,
  "durationScale": 1.0,
  "springs": {
    "expressive": { "dampingRatio": 0.72, "stiffness": 380.0 },
    "standard":   { "dampingRatio": 0.85, "stiffness": 500.0 },
    "snappy":     { "dampingRatio": 0.90, "stiffness": 900.0 }
  }
}
```

---

## 3. PixelMotion 套件通道（`system.motion.v1`）

AuroraAOSP 已将 PixelMotion 动效套件完整接入 Prism，系统侧会在主题发布时将 `motion.json` 同步至 `/data/system/prism/active/motion.json`。主题可以精细控制 7 个动效原语（Primitives）：

| 原语 Key | 作用场景 | 典型可调维度 |
|---|---|---|
| `opening` | 应用从桌面图标启动展开 | 缩放起始比、圆角插值弹簧、图标淡出时机 |
| `homeLanding` | 手势返回桌面落位 | 图标回弹过冲、壁纸缩放恢复、落点阻尼 |
| `workspaceShift` | 桌面翻页与微移视差 | 页面倾斜/位移幅度、惯性阻尼 |
| `pageRecoil` | 桌面滑到首尾页边缘回弹 | 边缘拉伸系数、回弹弹簧刚度 |
| `recentsDock` | 最近任务与 Dock 栏联动 | Dock 位移补偿、卡片间距、背景模糊跟随 |
| `ambientAod` | 熄屏显示（AOD）到锁屏过渡 | 时钟位移动画、亮度渐变曲线 |
| `splashLayers` | 应用启动屏（SplashScreen）多层退场 | 前景图标与背景层分离延迟与缩放 |

### 示例片段

```json
{
  "pixelMotion": {
    "opening": {
      "enabled": true,
      "stiffness": 420.0,
      "dampingRatio": 0.78
    },
    "homeLanding": {
      "enabled": true,
      "stiffness": 360.0,
      "dampingRatio": 0.72
    },
    "workspaceShift": { "enabled": true, "intensity": 1.0 },
    "pageRecoil":     { "enabled": true, "intensity": 0.85 },
    "recentsDock":    { "enabled": true, "dockOffsetScale": 1.0 },
    "ambientAod":     { "enabled": true, "durationMs": 450 },
    "splashLayers":   { "enabled": true, "staggerMs": 40 }
  }
}
```

---

## 4. MotionVm 自定义曲线（进阶）

当标准弹簧与贝塞尔曲线无法表达特定风格（例如 Win10 Metro 的阶跃停顿或复古电子感）时，可在 `motion.json` 中内联 MotionVm 字节码程序：

- **输入寄存器**：进度 `t`（`0.0..1.0`）、速度 `v`（可选）。
- **输出寄存器**：映射后的进度值 `out`（允许超出 `[0, 1]` 以表达过冲）。
- **安全校验**：打包与运行时都会校验指令数 `<= 64` 且无回边（No Loops）；校验失败时自动回退到 `spring.standard`，不影响主题其余部分生效。

---

## 5. 调试与验证建议

1. **先调弹簧，再调 PixelMotion**：确保 `springs.standard` 在设置页与弹窗中手感自然，再微调 `homeLanding` 与 `recentsDock`。
2. **避免极端低阻尼**：`dampingRatio < 0.45` 会导致桌面图标落位长时间震荡，影响连续手势响应。
3. **关闭单项原语**：若主题不希望干预某类系统动画（如 `ambientAod`），直接设 `"enabled": false` 即可交回系统默认实现。
