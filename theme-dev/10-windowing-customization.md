# 10. 窗口管理与多任务自定义（`windowing.host.v1`）

> 面向 Prism 主题开发者。通过 `windowing.host.v1`，你可以像完全重做桌面一样，自由定义多窗口工作区形态（如锤子一步 OneStep 4.0、台前调度 Stage Manager、平铺窗口管理器 Tiling WM 或侧边悬浮坞）。

## 1. 在 `manifest.json` 中声明

```json
{
  "surfaces": {
    "windowing.host.v1": {
      "enabled": true,
      "protocol_version": 1,
      "guest_package": "com.aurora.prism.guest.onestep",
      "guest_service": "com.aurora.prism.guest.onestep.OneStepGuestService",
      "guest_process": ":prism_windowing_guest"
    }
  }
}
```

## 2. 可调用的 Host 能力（`IPrismWindowingHost`）

| 能力类别 | 核心接口 | 说明 |
| --- | --- | --- |
| 原生多窗口槽位 | `createTaskSlot` / `launchAppInSlot` / `launchIntentInSlot` | 基于 WMShell `TaskView` 嵌入真实应用与设置页 |
| 布局与原子互换 | `updateSlotLayout` / `swapSlots` / `focusSlot` / `promoteSlotToFullscreen` / `closeSlot` | 实时调整位置/圆角/Z 序、主侧平滑互换、弹出全屏 |
| 内置桌面切换 | `getInstalledLaunchers` / `setEmbeddedHomeLauncher` / `showEmbeddedHomeInSlot` | 在工作区槽位内直接嵌入任意已安装桌面 |
| 顶栏系统组件 | `getMediaState` / `sendMediaAction` / `getNavigationState` | 实时媒体播放控制、高德/地图进行中导航指引 |
| 跨应用分享 | `getRecentClipboardItems` / `dispatchCrossAppShare` | 将剪贴板或拖拽内容直接发送到目标槽位应用 |
| 手势与背景 | `setCornerTriggerConfig` / `setWorkspaceBackground` / `exitWorkspaceMode` | 配置双上角触发区与灵敏度、壁纸模糊同步 |

## 3. 参考实现：Clean-Room OneStep 4.0

`aurora-patches/patches/uwu/prism-windowing-host/guest-onestep4/` 提供了完整的 Apache-2.0 锤子一步 4.0 实现，包含主窗 + 3~6 侧窗智能分配、左右上角自动镜像、顶栏应用/媒体/导航/录音剪贴切换、内置桌面切换与窗口化设置面板。
