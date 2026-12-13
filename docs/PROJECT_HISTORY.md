# FrpDesk · 项目演变与接手指南

一套仓库，两种独立程序：Windows 桌面管理器和飞牛原生应用。两端分别保存配置与运行状态。

**接手分支**：[`main`](https://github.com/YM040923/FrpDesk/tree/main) · [核对时的文件树 `8f6be846`](https://github.com/YM040923/FrpDesk/tree/8f6be846155de883274b477d981150aa4571f1e7) · 可对照的发行标签：[windows-v0.1.10](https://github.com/YM040923/FrpDesk/releases/tag/windows-v0.1.10)

## 为什么这样做

用户关心的不只是能否启动，还包括关掉窗口后是否继续运行、系统重启后是否自启、升级时是否保留原选择。这三种状态需要分别处理。

## 关键变化

日期按 Git 记录的 UTC 提交日排列；分支并行时，以对应提交和文件树为准。

### 2026-10-12

- **Windows 起点** · [`35cb172`](https://github.com/YM040923/FrpDesk/commit/35cb17280efd11535f50be3e044e6ea41fba1f7c)  
  先建立 Windows 桌面应用。
- **纳入 fnOS 原生版** · [`84f3b65`](https://github.com/YM040923/FrpDesk/commit/84f3b65769e000fac50f6b99393d9e090c2500b9)  
  区分两端源码、安装和配置，避免拿 Windows 版本号推断飞牛包行为。

### 2026-10-21

- **加固桌面配置和生命周期** · [`f0e5d58`](https://github.com/YM040923/FrpDesk/commit/f0e5d580921d44221282c6814df80b1575e26123)  
  0.1.9 调整 TOML 处理、服务生命周期与界面响应。

### 2026-10-22

- **把后台开关放到概览** · [`77bb6b7`](https://github.com/YM040923/FrpDesk/commit/77bb6b7834c5271a3d82574a3209bffd75502f6b)  
  0.1.10 让常用的后台运行选择在主界面可见。

### 2026-12-13

- **升级时延续运行状态** · [`794c459`](https://github.com/YM040923/FrpDesk/commit/794c45903bab8eaffa130d66ffc10bc43135188b)  
  飞牛端处理安装升级与原运行状态的关系。
- **保留开机偏好** · [`8f6be84`](https://github.com/YM040923/FrpDesk/commit/8f6be846155de883274b477d981150aa4571f1e7)  
  补上嵌套卸载回调可能干扰启动偏好的场景。

## 从哪里读起

以下链接固定到核对时的版本。开始修改前请比较接手分支的后续变化。

- [`FrpDesk.WinUI`](https://github.com/YM040923/FrpDesk/tree/8f6be846155de883274b477d981150aa4571f1e7/FrpDesk.WinUI)
- [`FrpDesk.Runtime`](https://github.com/YM040923/FrpDesk/tree/8f6be846155de883274b477d981150aa4571f1e7/FrpDesk.Runtime)
- [`fnos-frpdesk`](https://github.com/YM040923/FrpDesk/tree/8f6be846155de883274b477d981150aa4571f1e7/fnos-frpdesk)
- [`README-WINDOWS.md`](https://github.com/YM040923/FrpDesk/blob/8f6be846155de883274b477d981150aa4571f1e7/README-WINDOWS.md)
- [`RELEASE_NOTES.md`](https://github.com/YM040923/FrpDesk/blob/8f6be846155de883274b477d981150aa4571f1e7/RELEASE_NOTES.md)
- [`tests`](https://github.com/YM040923/FrpDesk/tree/8f6be846155de883274b477d981150aa4571f1e7/tests)

## 下一次怎样验证

Windows 用两个不含真实凭据的样例检查配置往返、窗口退出与后台开关；飞牛用隔离环境分别从运行和停止两种状态升级，并交叉检查自启开关。Windows 安装器通过不等于飞牛升级通过。

记录整理于 2026-12-14。本页描述版本证据和建议验证方法，不代表重新构建、部署或验收。
