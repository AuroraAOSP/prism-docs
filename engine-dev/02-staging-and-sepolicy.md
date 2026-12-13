# 02. 暂存契约（Staging Contract）、原子发布与 SELinux 策略

> **适用场景**：排查主题应用后系统未生效、跨进程竞态读取、安全模式回退或 `avc: denied` 权限拦截。

---

## 1. `/data/system/prism/` 目录结构契约

Prism 采用**无锁只读目录树 + 单调代数计数器 + 原子目录替换**机制向所有系统进程广播主题状态：

```text
/data/system/prism/
├── generation.txt            # 单调递增版本号（整数文本），消费者按 500ms 或 2s 节流轮询
├── safe_mode.flag            # 存在时强制禁用全部系统通道，立即回退 AOSP 默认实现
├── .active-N/                # 发布过程中的临时目录，写完并 fsync 后原子切换
└── active/                   # 当前生效目录（消费者只读）
    ├── icons/
    │   ├── system_map.json
    │   └── launcher_map.json # 注意：资源文件名均为扁平 basename
    ├── audio/
    │   └── effects.json
    ├── qs_header/
    │   └── config.json
    ├── udfps/
    │   └── config.json
    ├── haptics.json
    ├── motion.json
    ├── glass.json
    ├── volume_panel.json
    └── power_menu.json
```

---

## 2. 原子发布时序与广播协议

1. **校验**：`prism-runtime`（`PackIo` / `PackContract`）验证 `.prism` 完整性、大小上限、AGSL/MotionVm/ReDoS 规则。
2. **解包写入临时目录**：`prism-system-bridge` 将解包后的 JSON 与媒体资产写入 `/data/system/prism/.active-<nextGen>/`。
   - **关键坑点**：`copyResource()` 在拷贝资产时会剥离相对路径仅保留 basename，因此生成 `launcher_map.json` 与 `system_map.json` 时，写入的映射值必须同步规范为裸文件名。
3. **原子切换**：将 `.active-<nextGen>` 原子切换为 `active/`，随后更新 `generation.txt` 为 `<nextGen>`。
4. **广播通知**：发送 `org.prismengine.action.THEME_CHANGED` 系统广播。
   - 对实时性敏感或已注册监听器的消费者（如 `SoundEffectsHelper`）通过广播触发刷新（带节流防抖，音效为 5 秒节流）。
   - 对高频无状态读取的消费者（如 `ResourcesImpl`、Launcher、SystemUI 渲染路径）通过 `generation.txt` 进行 500ms 或 2s 节流轮询，避免遗漏广播或在进程冷启动时状态不同步。

---

## 3. 安全模式（`safe_mode.flag`）

- 当主题包导致系统界面异常、SystemUI 崩溃或开发者需要快速对比原生效果时，创建 `/data/system/prism/safe_mode.flag`。
- **强约束**：所有系统消费者在加载 `active/` 任何文件前，必须先检测 `safe_mode.flag` 是否存在；一旦存在，直接跳过加载并清空内存缓存，恢复 AOSP 默认行为。

---

## 4. SELinux 策略配置

SELinux 标签与策略位于 `platform_vendor_uwu`：
- **文件类型标签**：`prism_theme_data_file`（覆盖 `/data/system/prism(/.*)?`）。
- **核心策略文件**：
  - `platform_vendor_uwu/sepolicy/private/prism_theme.te`
  - `platform_vendor_uwu/sepolicy/private/prism_staging.te`

### 权限边界原则
- **仅发布桥可写**：只有 `prism-system-bridge` 对应的特权域拥有对 `prism_theme_data_file` 的 `create` / `write` / `rename` / `unlink` 权限。
- **消费者严格只读**：`system_server`、`platform_app`、`priv_app`、`untrusted_app`（如需读取共享资源）及 `system_app` 仅授予 `r_dir_perms` / `r_file_perms`，禁止跨进程写入。

### 排查 `avc: denied`
```bash
adb logcat -b all | grep -E "avc:.*prism_theme_data_file"
```
新增系统通道文件时，只要文件位于 `/data/system/prism/active/` 下且继承 `prism_theme_data_file` 上下文，通常无需新增文件类型，只需确认新消费者进程域已包含对 `prism_theme_data_file` 的只读规则。
