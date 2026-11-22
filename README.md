# STM32 学习项目合集

学习 STM32 过程中做的 **23 个练习工程**，全部由 STM32CubeMX 生成、Keil MDK-ARM 编译。
主控芯片为 **STM32F103** 系列（C8T6 / RBT6 等）。

这份仓库只保留自己写的代码，不含 ST HAL 库和编译产物——库可以从 `.ioc` 一键重新生成。

---

## 每个工程包含什么

```
工程名/
├── Core/
│   ├── Inc/              # main.h、外设头文件
│   └── Src/              # main.c、外设初始化、中断
├── User/  或 board/      # 自定义外设驱动（部分工程有）
├── 工程名.ioc            # CubeMX 配置
└── MDK-ARM/
    ├── 工程名.uvprojx    # Keil 工程
    └── startup_*.s       # 启动文件
```

**没有提交**：`Drivers/`（HAL 库，每份 60~90 MB）、编译中间文件。

---

## 怎么编译

1. 用 **STM32CubeMX** 打开子目录里的 `.ioc` 文件
2. `Project → Generate Code` —— 会自动把 `Drivers/`（HAL 库）补齐
3. 用 **Keil MDK** 打开 `MDK-ARM/*.uvprojx`，F7 编译

不想用 CubeMX 的话，把对应芯片的 HAL 库手动放进 `Drivers/` 目录也可以。

---

## 工程一览

### 基础外设与定时器

| 工程 | 内容 |
|---|---|
| `breathinglight` | PWM 呼吸灯 |
| `LED001` | GPIO 输出、LED 点亮 |
| `RUN_Horse_Light` | 跑马灯 |
| `KEY_success` | 按键输入与消抖 |
| `test_PWM` | PWM 输出测试 |
| `TIM_Interupt` | 定时器中断 |
| `TIM01_again` / `TIM01_Failed` | 定时器实验的成功版与失败版（留作对比） |

### 显示与通信

| 工程 | 内容 |
|---|---|
| `OLED_JKD` | OLED 显示驱动 |
| `XMF_OLED` | OLED 综合显示 |
| `OLED_ADC_follow` | OLED 显示 ADC 采样值 |
| `UART_draw` | 串口输出数据用于上位机绘图 |
| `UART01_follow` | 串口收发 |

### ADC 采样

| 工程 | 内容 |
|---|---|
| `ADC_Follow` | ADC 采样与跟随 |

### CAN 总线与电机

| 工程 | 内容 |
|---|---|
| `can` | CAN 总线基础收发 |
| `can_motor` | CAN 控制电机 |
| `motor_feedback` | 电机编码器测速反馈 |
| `ZKD_Can_motor` | CAN 电机闭环控制 |

### 综合练习

| 工程 | 内容 |
|---|---|
| `test_1` / `test_2` / `test_3` | 阶段性综合测试 |
| `STM32F103C8T6_stop_follow` | 小车停车与跟随 |
| `training_try` | 综合训练 |

---

## 说明

这些是学习过程中的练习代码，不是产品级工程：命名、注释、参数都比较随意，
部分工程保留了失败版本（`TIM01_Failed`），是为了留住当时的调试过程。

如果某个工程的用途在这份 README 里写得不准确，以 `Core/Src/main.c` 为准。

## License

[MIT](LICENSE)
