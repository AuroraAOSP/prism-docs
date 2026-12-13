# 07. 可调属性、打包校验与调试指南

> **适用对象**：准备定义用户可调参数、打包 `.prism` 文件、排查导入失败或在真机上验证效果的主题开发者。

---

## 1. `properties.json`：向用户暴露可调参数

`properties.json` 用于声明用户在 Prism Studio 中可实时微调的主题参数（如圆角半径、毛玻璃强度、高亮色偏移、音量面板风格等）。

- **设计原则**：只暴露有明确视觉收益的参数（建议 3–10 项），避免把底层 token 全部堆给用户。
- **默认值必填**：每个属性必须提供合法的 `default`，确保用户在未调整时呈现主题的基准设计。
- **常用类型**：`boolean`（开关）、`float` / `int`（带 `min` / `max` / `step` 的滑块）、`enum`（下拉或分段选项）、`color`（颜色选择）。

```json
{
  "version": 1,
  "properties": [
    {
      "key": "glass.blurRadius",
      "label": "毛玻璃模糊半径",
      "type": "float",
      "min": 0.0,
      "max": 32.0,
      "step": 2.0,
      "default": 18.0
    },
    {
      "key": "volume.style",
      "label": "音量面板样式",
      "type": "enum",
      "options": ["DEFAULT", "EXPANDABLE", "ONE_UI", "MYUI", "COLOR_OS"],
      "default": "DEFAULT"
    }
  ]
}
```

---

## 2. 打包规范与提交前检查清单

`.prism` 本质上是一个**无加密的标准 ZIP 归档**（必须使用 STORED 或 DEFLATE，禁止密码保护与符号链接）。

### 打包前逐项核对
1. **根目录 5 个必备 JSON 齐全**：`manifest.json`、`archetype.json`、`motion.json`、`tokens.json`、`properties.json`，且均位于 ZIP 根目录（不要多套一层外层文件夹）。
2. **体积红线**：
   - 单个 JSON `<= 128 KiB`
   - 单个 AGSL 着色器 `<= 32 KiB`（UTF-8、无 `\0` 空字节、路径严格匹配 `shaders/([a-z0-9_-]{1,48})\.agsl`）
   - 单张图片 `<= 4 MiB`（系统图标仅 PNG/WebP，禁止 XML/SVG）
   - 单个字体 `<= 16 MiB`
   - 整包总大小 `<= 24 MiB`（含系统图标集或字体时 `<= 32 MiB`）
3. **规则与安全红线**：
   - `motion.json` 字节码 `<= 64` 条指令且无循环
   - 正则文本替换规则 `<= 32` 条（需通过 ReDoS 安全检测，避免嵌套量词如 `(a+)+`）
   - `iconMap` 映射 `<= 512` 条，十六进制码点 `<= 0x10FFFF`
   - 系统图标包总条目 `<= 2048`，系统/桌面映射各自 `<= 512`，且映射值均为**裸文件名**

### 快速打包命令示例
```bash
# 在主题源码根目录执行（确保 manifest.json 在当前目录）
zip -r ../my-theme.prism manifest.json archetype.json motion.json tokens.json properties.json shaders/ assets/ icons/ audio/
```

---

## 3. 真机调试与故障排查

### 查看当前已生效的暂存状态（需 `adb`）
```bash
# 查看当前代数（每次成功应用主题递增 1）
adb shell cat /data/system/prism/generation.txt

# 检查是否误入安全模式（存在该文件时所有系统通道会被禁用）
adb shell ls -l /data/system/prism/safe_mode.flag

# 检查当前激活目录中的产物
adb shell ls -la /data/system/prism/active/
```

### 常见失败原因速查

| 现象 | 最常见原因 | 处理方式 |
|---|---|---|
| 导入直接报错 `PackContract` 校验失败 | 缺少 5 个必备 JSON 之一，或外层多包了一级目录 | 用 `unzip -l xxx.prism` 确认 `manifest.json` 位于根目录 |
| AGSL 效果不显示或回退纯色 | 路径不符合 `shaders/[a-z0-9_-]{1,48}.agsl` 或包含非法语法/超 32 KiB | 检查文件名大小写（必须全小写）与 UTF-8 编码 |
| 桌面图标未替换 | `launcher_map.json` 写了带路径的值，或使用了 SVG/XML | 改为裸文件名，并转换图片为 PNG/WebP |
| 切换主题后提示音没立刻变化 | `SoundEffectsHelper` 对 `THEME_CHANGED` 有 5 秒节流 | 等待 5 秒后再次测试 |
| 所有系统通道均无效果 | `/data/system/prism/safe_mode.flag` 存在 | 在 Prism Studio 中关闭安全模式或移除标志文件后重新应用 |

---

## 4. 参考官方内置范例主题

仓库 `external/aurora-prism-studio/bundled-themes/` 提供 3 个风格迥异的官方基准包，制作新主题时建议直接拆包参考：
- `md3-expressive.prism`：标准 MD3 Expressive 现代圆润风格
- `win10-metro.prism`：强几何直角与磁贴拓扑范例
- `hyperos-miuix.prism`：高通透毛玻璃与圆角卡片范例
