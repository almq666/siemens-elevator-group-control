# 三部十层电梯群控｜Siemens S7-1200

> “西门子杯”中国智能制造挑战赛离散行业自动化（逻辑算法）方向最终提交工程：三台电梯、十个楼层、群控调度与 HMI 联调。

![硬件联调现场](evidence/hardware-test.jpg)

## 项目概览

项目使用三套 S7-1200 站点模拟三台电梯，由群控逻辑统一处理厅外呼梯、轿内选层与运行状态，并通过 WinCC/HMI 完成监控和联调。仓库中的 `.zap21` 是最终提交工程包，可直接用 TIA Portal V21 还原。

## 已实现模块

- 三梯十层呼梯登记与方向调度
- 单梯运行、楼层位置计数和目标楼层选择
- 开关门控制、平层与门锁条件联锁
- 检修、消防司机运行与故障保护
- 群控代价参数、速度因素与空闲梯待命策略
- 轿内按钮、楼层指示、方向、照明、风扇、满载与故障等 I/O 映射
- PC HMI / WinCC 监视与现场设备联调

## 系统关系

```text
WinCC / PC HMI
       │
群控调度与公共呼梯
  ┌────┼────┐
1 号梯 2 号梯 3 号梯
  │     │     │
楼层、门锁、方向、按钮与状态 I/O
```

## 工程文件

| 路径 | 内容 |
| --- | --- |
| `project/three-elevators-ten-floors.zap21` | TIA Portal V21 最终归档工程 |
| `evidence/hardware-test.jpg` | PLC 箱、HMI 与工程站联调记录 |

## 打开方式

- TIA Portal V21
- STEP 7 Basic V21
- WinCC Basic / Comfort / Advanced V21

在 TIA Portal 中选择“检索项目”或直接打开 `.zap21` 归档文件，恢复后检查三套 S7-1200 站点与 HMI 连接。

## 公开边界

本仓库只保留最终提交工程和一张不含个人身份信息的联调图。报名表、发票、团队合照、临时测试版本、测评缓存和软件工具均未公开。

`Siemens S7-1200` · `TIA Portal V21` · `PLC` · `WinCC` · `Elevator Group Control` · `Industrial Automation`
