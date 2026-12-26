# 你好，我是 long5021314

自动化专业在读。喜欢把真正能跑起来的东西开源出来：一边是 STM32 / 嵌入式控制，一边是 Python 桌面工具与本地自动化。

## 代表项目

### 🚗 [em-line-follower](https://github.com/long5021314/em-line-follower) — 电磁循迹小车 · 单圈 42.985 s

STM32F103C8T6 + 双水平电感 + L298N，纯 C 手写控制环（无 RTOS）。差比和归一化 + 位置式 PD + 弯道切内 + 丢线保护 + 自动停车。
仓库含完整技术记录（含 16 次失败尝试与定量分析）、接线文档与可直接烧录的 hex。MIT。

### 🔌 [cuktech-10u-widget](https://github.com/long5021314/cuktech-10u-widget) — 酷态科 10 号 Ultra 桌面悬浮窗

Windows 桌面悬浮窗，通过本地蓝牙控制充电器；带过压防护、充满自动停，并提供本地 HTTP API 与 CLI 方便脚本 / Agent 调用。
Python + pywebview，带 Release 发行包。MIT。

## 工具栈

`STM32F103` · `Keil MDK` · `C` · `Python` · `pywebview` · `BLE` · `Windows` · `PD / PID 控制` · `Git`

## 交流

- 问题、建议、复现：欢迎在对应仓库开 Issue
- 两个项目都按 MIT 协议开源，欢迎 fork / 提 PR
