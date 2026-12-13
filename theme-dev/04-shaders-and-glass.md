# 04 · 沙盒 AGSL 着色器与液态玻璃配置

> **何时读取**：编写 `shaders/<name>.agsl` 自定义像素特效，或配置 `system/glass.json` 调整系统各表面的液态玻璃光学质感时。

---

## 1. 沙盒 AGSL 着色器（`shaders/<name>.agsl`）

Prism 支持在主题包中携带标准 Android 13+ AGSL 像素着色器，通过 `RuntimeShader` + `RenderEffect.createRuntimeShaderEffect(shader, "content")` 在 GPU 像素管线沙盒运行。

### 放置与绑定
1. 将着色器源码放在 `shaders/<name>.agsl`（文件名须匹配 `^[a-z0-9_-]{1,48}\.agsl$`）。
2. 在 `archetype.json` 中绑定到目标槽位：

```json
{
  "shaders": {
    "surface": null,
    "capsule": "hyper_sheen"
  }
}
```

- `surface`：作用于节点/卡片容器表面。
- `capsule`：作用于悬浮胶囊底栏。
- 未绑定（`null`）时**零 GPU 额外开销**。

### 标准 Uniform 契约

引擎按着色器内是否声明对应 uniform 条件注入，无需全部声明：

| Uniform 名称 | 类型 | 含义 |
|---|---|---|
| `content` | `uniform shader` | 必选：原始渲染内容纹理 |
| `resolution` | `uniform float2` | 当前表面像素宽高 `(width, height)` |
| `corner` | `uniform float` | 表面圆角半径（px） |
| `press` | `uniform float` | 按压状态归一化进度（`0.0` ~ `1.0`） |
| `accentColor` | `uniform float4` | 当前主题强调色 RGBA（`0.0` ~ `1.0`） |

### 最小示例（`shaders/hyper_sheen.agsl`）

```glsl
uniform shader content;
uniform float2 resolution;
uniform float4 accentColor;

half4 main(float2 fragCoord) {
    half4 base = content.eval(fragCoord);
    float2 uv = fragCoord / max(resolution, float2(1.0));
    float sheen = smoothstep(0.0, 0.35, 1.0 - uv.y) * 0.12;
    return half4(base.rgb + half3(accentColor.rgb) * half(sheen), base.a);
}
```

### 安全限制与降级
- 单文件上限 `32 KiB`，必须为合法 UTF-8 且禁止空字节。
- 若设备 GPU 编译失败，引擎会按源码内容哈希缓存失败状态，静默回退到无着色器渲染，**绝不逐帧重试或崩溃**。

---

## 2. 液态玻璃光学配置（`system/glass.json`）

AuroraAOSP 统一采用基于 **SurfaceFlinger `BackgroundBlurDrawable` + Kyant0 方向性菲涅尔高光边缘** 的 Prism 玻璃管线，可由主题包统一配置并对特定系统面板做独立覆写：

```json
{
  "enabled": true,
  "blurRadiusDp": 28,
  "refractionStrength": 0.35,
  "rimAlpha": 0.28,
  "tintAlpha": 0.16,
  "volumePanelOverride": {
    "enabled": true,
    "blurRadiusDp": 32,
    "rimAlpha": 0.35
  },
  "powerMenuOverride": {
    "enabled": true,
    "blurRadiusDp": 36,
    "dimAlpha": 0.55
  }
}
```

- **覆盖范围**：QS 快捷设置面板、锁屏组件、音量面板（含 ColorOS 液态灵动条）、Compose 电源菜单、多任务 Dock（`useGlass: true`）。
- **用户优先级**：用户在 Prism Studio 或 `uwuSettingsExt` 中手动关闭玻璃时，立即恢复原生纯色表面。
