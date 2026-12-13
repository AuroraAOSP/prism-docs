# 01 · `.prism` 包结构与 `manifest.json`

> **何时读取**：新建 `.prism` 主题包、声明能力（capabilities）、整理 `resources/` 静态资源时。

---

## 1. 标准目录结构

`.prism` 是一个未加密的 ZIP 压缩包，根目录必须包含 5 个核心 JSON：

```text
my-theme.prism (ZIP)
├── manifest.json                 # [必选] 元信息、版本、能力声明
├── archetype.json                # [必选] 拓扑结构、槽位树、参数化控件与着色器绑定
├── motion.json                   # [必选] UI 内部动效与 MotionVm 表达式
├── tokens.json                   # [必选] 配色、字体、图标字体、间距、文本管道
├── properties.json               # [必选] 暴露给 Prism Studio 的作者可调属性
├── shaders/                      # [可选] 沙盒 AGSL 着色器（^[a-z0-9_-]{1,48}\.agsl$）
│   └── hyper_sheen.agsl
├── apps/                         # [可选] 单应用定向定制层
│   └── org.prismengine.studio/
│       ├── archetype.json
│       ├── motion.json
│       └── tokens.json
├── system/                       # [可选] 系统级通道配置
│   ├── icons.json
│   ├── audio.json
│   ├── haptics.json
│   ├── qs_header.json
│   ├── udfps.json
│   ├── lockscreen.json
│   ├── motion.json
│   ├── glass.json
│   ├── volume_panel.json
│   └── power_menu.json
└── resources/                    # [可选] 内容寻址静态资源池（小写 SHA-256）
    ├── <sha256>.png
    ├── <sha256>.webp
    └── <sha256>.ttf
```

---

## 2. `manifest.json` 字段说明

```json
{
  "id": "aurora-example-theme",
  "name": "Aurora Example",
  "version": 1,
  "packFormat": 1,
  "minEngineVersion": 1,
  "author": "YourName",
  "license": "Apache-2.0",
  "capabilities": [
    "archetype.layout.v1",
    "motion.vm.v1",
    "editor.properties.v1",
    "system.icons.v1",
    "system.motion.v1"
  ]
}
```

### 已注册能力列表（Capabilities）

| 类别 | Capability ID | 说明 |
|---|---|---|
| 核心 UI | `archetype.layout.v1` | 壳/集合拓扑、槽位树、`controlRecipe`、AGSL 槽位 |
| 核心 UI | `motion.vm.v1` | MotionVm 表达式与 UI 物理曲线 |
| 核心 UI | `editor.properties.v1` | Prism Studio 实时调节属性面板 |
| 系统通道 | `system.icons.v1` | 全局系统 drawable 与桌面图标替换 |
| 系统通道 | `system.audio.v1` | 系统 UI 交互音效替换 |
| 系统通道 | `system.haptics.v1` | 系统滑块/交互触感序列 |
| 系统通道 | `system.qs_header.v1` | 快捷设置顶栏背景图与时段切换 |
| 系统通道 | `system.udfps.v1` | 屏下指纹静态图/帧动画 |
| 系统通道 | `system.lockscreen.v1` | 锁屏时钟样式与种子色 |
| 系统通道 | `system.motion.v1` | PixelMotionSuite 全局物理动效/Dock/AOD/启动页 |
| 保留未消费 | `system.wallpaper.v1` / `system.font.v1` | 当前 Framework 消费端尚未落地，暂勿依赖 |

> 声明了引擎不认识的必需能力时，运行时会输出明确诊断信息并安全回退到 `md3-expressive` 基线。

---

## 3. `resources/` 资源池与校验规则

- **命名规范**：`resources/<64位小写hex SHA-256>.<ext>`，加载期会校验内容哈希与文件魔数。
- **允许类型**：`png`、`jpg`/`jpeg`、`webp`、`ttf`、`otf`。
- **禁止类型**：任何可执行文件、DEX/SO、XML/SVG（防止向系统 `ResourcesImpl` 注入可执行属性解析路径）。
- **体积限制**：
  - 单 JSON 文件：`≤ 128 KiB`
  - 单 AGSL 着色器：`≤ 32 KiB`（纯 UTF-8，禁止空字节）
  - 单图片资源：`≤ 4 MiB`；单字体资源：`≤ 16 MiB`
  - 整包压缩/解压总量：常规 `≤ 24 MiB`，含系统图标/字体扩展至 `≤ 32 MiB`
