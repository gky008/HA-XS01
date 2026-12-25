# AVATTO HA-XS01（4.0 寸屏版）硬件 GPIO 与接口说明

## 1. 产品与固件版本

| 项目 | 内容 |
|---|---|
| 产品 | AVATTO i-Feel HA-XS01（4.0 寸屏版） |
| 适用固件 | `Avatto.HA-XS01 version 1.0.3`（ESPHome 2026.4.3 / ESP-IDF 5.5.4） |
| 主控 | ESP32-P4NRW32X（RISC-V，ESP32-P4） |
| 显示 | 4.0" TFT，720×720，MIPI-DSI 2-Lane，驱动 IC FL7703 |
| 触摸 | CHSC5448（I2C，轮询模式） |
| 音频 | ES8311 音频 DAC + ES7210 音频 ADC |
| 无线 | ESP32-C6 模块（SDIO / ESP-Hosted） |
| 调试接口 | CH343P USB 转 UART |

> 本文仅适用于 4.0 寸 720×720 版本（固件 v1.0.3）。480×854 / ST7102 / Sitronix 版本属于其它硬件版本，不适用于本说明。

## 2. GPIO 分配汇总

| GPIO | 功能 | 方向/说明 | 对应芯片或接口 |
|---:|---|---|---|
| 7 | I2C SDA | 双向，上拉，400 kHz | ES8311 / ES7210 / CHSC5448 |
| 8 | I2C SCL | 双向，上拉，400 kHz | ES8311 / ES7210 / CHSC5448 |
| 9 | I2S Speaker DOUT | 输出 | ES8311 DSDIN |
| 10 | I2S LRCLK / WS | 输出 | ES8311 / ES7210 |
| 11 | I2S Microphone DIN | 输入 | ES7210 SDOUT |
| 12 | I2S BCLK / SCLK | 输出 | ES8311 / ES7210 |
| 13 | I2S MCLK | 输出 | ES8311 / ES7210 |
| 23 | 触摸复位 | 输出 | CHSC5448 RESET |
| 26 | LCD 背光 PWM | 输出（LEDC PWM） | 背光驱动 |
| 27 | LCD 复位 | 输出 | MIPI-DSI 面板 |
| 32 | 继电器通道 1 | 输出 | 继电器控制（Switch 1） |
| 46 | 继电器通道 2 | 输出 | 继电器控制（Switch 2） |
| 53 | 音频功放使能 | 输出 | 音频功率放大器 |

### 未使用的 GPIO

- `GPIO5`：未使用；本版本触摸为轮询模式，无触摸中断脚。
- `GPIO33`：网表标注为 LCD 背光使能，但固件未配置该 GPIO（背光由 GPIO26 PWM 控制）。
- `GPIO28`、`GPIO29`、`GPIO52`：本版本未使用。
- `GPIO54`、`GPIO6`、`GPIO14`–`GPIO19`：ESP32-C6 / SDIO 相关（见第 3.6 节），不通过普通 GPIO 驱动控制。

## 3. 子系统说明

### 3.1 I2C 总线（GPIO7 / GPIO8）

- 400 kHz，SDA/SCL 上拉使能。
- 挂载设备：ES8311（音频 DAC，0x18）、ES7210（音频 ADC，0x40）、CHSC5448（触摸，0x2E）。

### 3.2 I2S 音频（GPIO9–GPIO13）

| 信号 | GPIO | 说明 |
|---|---:|---|
| MCLK | 13 | 主时钟 |
| BCLK / SCLK | 12 | 位时钟 |
| LRCK / WS | 10 | 帧时钟 / 左右声道时钟 |
| DAC 数据（DOUT） | 9 | ESP32-P4 → ES8311 DSDIN |
| ADC 数据（DIN） | 11 | ES7210 SDOUT → ESP32-P4 |

- 扬声器（Speaker）：I2S、48 kHz、16 bit、单声道，输出经 ES8311 与功放。
- 麦克风（Microphone）：I2S、16 kHz、16 bit、右声道，输入经 ES7210。
- 功放使能：GPIO53。

### 3.3 显示与触摸

#### 显示

- 分辨率：720×720
- 接口：MIPI-DSI，2-Lane
- 面板型号：`FL7703-720-PANEL`
- 复位脚：GPIO27
- 背光 PWM：GPIO26

与屏规格书 `HL040BHD8801ACT_Specification20240417.pdf` 对照：

| 项目 | 规格书 | 实际固件/接线 | 结论 |
|---|---|---|---|
| 尺寸/分辨率 | 4.0" 720×720 | 720×720 | 一致 |
| 显示驱动 IC | FL7703NI | FL7703-720-PANEL | 一致 |
| MIPI 通道 | 4-Lane | 固件 2-Lane，网表仅 D0/D1 | 不一致，实际为 2-Lane |
| 触摸 IC | FT6336U | CHSC5448 | 不一致，需确认屏批次/规格书版本 |

#### 触摸（CHSC5448）

- 接口：I2C（0x2E，GPIO7/8）
- 复位：GPIO23
- 中断：未使用（轮询模式）
- 说明：如触摸坐标异常，需确认实际屏批次触摸 IC 与对应驱动协议。

### 3.4 背光与功放

- LCD 背光 PWM：GPIO26（LEDC，100 Hz）。
- 背光使能：GPIO33 未由固件控制，硬件可能常使能或由其它电路控制。
- 音频功放使能：GPIO53。

### 3.5 继电器控制

- 通道 1：GPIO32（Switch 1）
- 通道 2：GPIO46（Switch 2）
- 由 ESP32-P4 GPIO 直接控制，无外部控制 MCU。

### 3.6 ESP32-C6（WiFi / BLE）与调试接口

- ESP32-C6 通过 SDIO 与 ESP32-P4 连接（ESP-Hosted）：

| ESP32-P4 GPIO | 连接 ESP32-C6 | 功能（按网表连接关系） |
|---:|---|---|
| GPIO19 | C6 IO18 | SDIO CLK |
| GPIO18 | C6 IO19 | SDIO CMD |
| GPIO14 | C6 IO20 | SDIO DATA0 |
| GPIO15 | C6 IO21 | SDIO DATA1 |
| GPIO16 | C6 IO22 | SDIO DATA2 |
| GPIO17 | C6 IO23 | SDIO DATA3 |
| GPIO6 | C6 IO2 | 待确认（中断/握手） |
| GPIO54 | C6 chip_pu | C6 使能 / 复位 |

- CH343P USB 转 UART：
  - GPIO37：CH343P RXD
  - GPIO38：CH343P TXD

## 4. 网络表差异与待确认项

1. **触摸 IC**：规格书写 FT6336U，固件使用 CHSC5448；需确认实际屏批次或更新版规格书。
2. **MIPI lane 数**：规格书标 4-Lane，实际接线与固件均为 2-Lane。
3. **GPIO33 背光使能**：未在固件中配置，需确认硬件默认状态。
4. **GPIO54 / GPIO6 / GPIO14–19**：属于 ESP32-C6 / SDIO 相关信号，由底层驱动管理。
5. **GPIO5**：本版本未使用（触摸轮询模式）。

## 5. ESPHome 基本驱动配置

项目已提供一份基于上述硬件配置的 ESPHome 基本驱动 YAML：

- `esphome/xs01-basic.yaml`
- 包含：ESP32-P4、PSRAM、MIPI-DSI 显示（FL7703 720×720 初始化序列）、CHSC5448 触摸、I2C、I2S、ES8311、ES7210、Speaker、Microphone、LEDC 背光、GPIO Switch（音频功放 / 继电器）、ESP32-C6 SDIO 配置。
- 该 YAML 已使用 ESPHome 2026.4.3 完成配置校验。
