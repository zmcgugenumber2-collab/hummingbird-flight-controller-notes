# 飞控代码结构与 PID 控制链路梳理

> 本文为本人对所用开源飞控工程的代码阅读与结构梳理笔记。原始工程来源：Gitee `gitee_Fei/Perfei-fly`（其 README 亦声明基于其他开源飞控迭代）。


// pidInitTable 的最后3项目前未使用
/* 6 acc_high */   {1.2f,  0.05f,0.05f,185.0f, 500.0f},  // 未使用
/* 7 vel_high */   {0.5f,  0.0f, 0.0f,300.0f, 500.0f},   // 未使用
/* 8 pos_high */   {1.0f,  0.0f, 0.0f,300.0f, 500.0f},   // 未使用
```

**建议：** 如果未来要做定高/定点，保留；否则可以删除。

---

## ✅ **完整的变量流转逻辑梳理**
```
┌─────────────────────────────────────────────────────────────┐
│                      主函数 (main.c)                         │
├─────────────────────────────────────────────────────────────┤
│  1. 读取传感器数据                                           │
│     MPU6050_DMP_Get_Data(&Pitch, &Roll, &Yaw)               │
│     MPU_Get_Gyroscope(&gx, &gy, &gz)                        │
│     MPU_Get_Accelerometer(&ax, &ay, &az)  ⚠️ 未使用        │
│                                                              │
│  2. 显示到OLED（调试用）                                     │
│     OLED_ShowSignedNum(...)                                  │
│                                                              │
│  3. PID计算                                                  │
│     PID_Update() ──────────┐                                │
│                            │                                 │
│  4. 电机输出               │                                 │
│     Motor_Update(Throttle, Pitch_output,                    │
│                  Roll_output, Yaw_output)                   │
└────────────────────────────┴─────────────────────────────────┘
                             │
        ┌────────────────────┘
        │
┌───────▼─────────────────────────────────────────────────────┐
│                     PID_Update (pid.c)                       │
├──────────────────────────────────────────────────────────────┤
│  输入：Pitch, Roll, Yaw (角度)                               │
│        gx, gy, gz (陀螺仪LSB值)                             │
│                                                              │
│  步骤1: 转换陀螺仪单位                                       │
│    gx_dps = gx / 16.4f  (LSB → deg/s)                       │
│                                                              │
│  步骤2: 外环（角度PID）                                      │
│    pitAngleOut = PidPosition(&allPid.pitAngle, ...)         │
│    输出期望角速度                                            │
│                                                              │
│  步骤3: 内环（角速度PID）                                    │
│    Pitch_output = PidPosition(&allPid.pitGyro, ...)         │
│    Roll_output  = PidPosition(&allPid.rolGyro, ...)         │
│    Yaw_output   = PidPosition(&allPid.yawGyro, ...)         │
│                                                              │
│  输出：Pitch_output, Roll_output, Yaw_output (±500)         │
└──────────────────────────────────────────────────────────────┘
                             │
        ┌────────────────────┘
        │
┌───────▼─────────────────────────────────────────────────────┐
│                  Motor_Update (Motor.c)                      │
├──────────────────────────────────────────────────────────────┤
│  输入：Throttle (30)                                         │
│        Pitch_output (±500), Roll_output, Yaw_output         │
│                                                              │
│  步骤1: 缩放控制量                                           │
│    p = Pitch_output * 0.1  (500 → 50)  ⚠️ 需修改MIX_SCALE │
│                                                              │
│  步骤2: 混控计算（X型）                                      │
│    m1 = throttle + p + r - y                                │
│    m2 = throttle + p - r + y                                │
│    m3 = throttle - p + r + y                                │
│    m4 = throttle - p - r - y                                │
│                                                              │
│  步骤3: 限幅 [0, 99]                                         │
│                                                              │
│  步骤4: 输出到电机                                           │
│    Motor1_SetSpeed(m1)                                       │
│    Motor2_SetSpeed(m2)                                       │
│    Motor3_SetSpeed(m3)                                       │
│    Motor4_SetSpeed(m4)                                       │
│                                                              │
│  输出：四个电机的PWM占空比 (0-99)                            │
└──────────────────────────────────────────────────────────────┘

