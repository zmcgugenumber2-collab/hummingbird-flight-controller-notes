# 蜂鸟微型飞控系统 —— 代码结构与 PID 学习笔记

> ⚠️ **来源声明：本仓库不包含原创飞控主干代码。**
> 所用工程基于 Gitee 开源项目 [`gitee_Fei/Perfei-fly`](https://gitee.com/gitee_Fei/Perfei-fly)（该项目 README 亦声明基于其他开源飞控迭代），
> 本仓库仅收录本人在学习与二次开发过程中整理的**代码架构梳理、PID 控制链路分析与调试笔记**，用于展示代码阅读与工程文档能力。

## 1. 背景

以 STM32 为主控的微型四轴飞行器，涉及 MPU6050 姿态解算、PID 双环控制、PWM 电机输出、无线遥控、电量检测与安全保护等模块。

## 2. 目录结构

```text
hummingbird-flight-controller-notes/
├── docs/
│   └── 飞控代码结构与PID解析.md    # 主函数 -> PID -> 电机输出的完整变量流转梳理
├── .gitignore
└── README.md
```

## 3. 笔记内容

- `main.c` 主循环的数据流：MPU6050 DMP 姿态读取 → OLED 调试显示 → `PID_Update()` → `Motor_Update()`；
- `pid.c` 中角度环 / 角速度环的误差计算、陀螺仪单位换算与限幅策略；
- 参数表中未启用项的标注与定高／定点扩展建议；
- 基于 FreeRTOS 的任务划分与 CPU 利用率优化思路（消除忙等待、优先级调度、中断优化）。

## 4. 为什么单独整理成文档仓库

在求职与复盘中，比「贴一份别人的开源代码」更有价值的是：**能讲清楚姿态解算与控制链路的每一环如何流转、参数如何整定、瓶颈在哪里**。因此本仓库按技术文档规范组织，不混淆代码版权归属。

## 5. 参考

- Perfei-fly 开源工程：<https://gitee.com/gitee_Fei/Perfei-fly>
- Perfei-fly 文档仓：<https://gitee.com/gitee_Fei/Perfei-fly_doc>

## License

笔记内容：MIT © 2026 Zhou Meichen；原始飞控代码版权归原作者所有。
