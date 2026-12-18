# ESP32-S3 智能健康监测手环硬件工程 (V2.0)

> 配套固件仓库：**[sekior11/ESP32-Smart-Health-Monitoring-Devices](https://github.com/sekior11/ESP32-Smart-Health-Monitoring-Devices)**  
> 基于 **嘉立创EDA专业版** 设计的超紧凑可穿戴 4 层 PCB（`34.04 × 38.00 mm`，R4mm 圆角），已通过严格 DRC 校验（0 错误），可直接提交嘉立创打板与 SMT 贴片。

---

## 核心特性

- **主控模组**：`ESP32-S3-MINI-1-N8`（板载 PCB 天线，内置 8MB Flash，支持原生 USB-C 烧录/调试与 NimBLE 蓝牙通信）
- **生理与运动传感**：
  - **Bottom 贴肤光学面**：`MAX30102EFD+T`（独立 `1.8V` 低噪声 LDO 供电，居中布局且避开主控热焊盘，贴合手腕采集 PPG 心率/血氧信号）
  - **Top 正面**：`MPU-6500` 6 轴 IMU（I2C `0x68`）
- **显示与触控接口**：`15P 0.5mm` 翻盖下接 FPC 座（`HC-FPC-0.5-15P-FH10`），单排线直连 1.28" `GC9A01` 圆形彩屏 + `CST816S` 电容触摸（含 `2N7002` 背光 PWM 调光）
- **电源与充电管理**：
  - `TYPE-C-16P`（含 `USBLC6-2SC6` ESD 保护与双 `5.1kΩ` CC 下拉）
  - `TP4054` 线性充电（`4.7kΩ` PROG 设定约 `213mA`，适配小容量可穿戴锂电池，`SH1.0-2P` 电池接口）
  - `AO3401A` + `1N5819WS` 电源无缝切换路径（插 USB 时自动由 VBUS 供电，同时独立充电）
  - `ME6211C33`（3.3V 系统电源）+ `ME6211C18`（1.8V PPG 专用电源）+ `MSK12C02` 总电源拨动开关（控制 LDO 使能）
  - 4 颗 `0Ω` 电源隔离调试电阻（`R13~R16`），支持分段上电测电流与故障隔离
- **四层板叠层与射频规范**：
  - 尺寸：`34.04 × 38.00 mm`（圆角 `R = 4 mm`）
  - 叠层：`L1 Top`（主器件与信号） / `L15 Inner1`（完整 GND 地平面） / `L16 Inner2`（电源/信号） / `L2 Bottom`（贴肤 PPG 传感器与局部去耦）
  - 天线净空区：顶部 `U1` 天线正下方四层全铜净空（无走线、无铺铜、无丝印侵入）
  - 丝印规范：全板 76 处矢量丝印（58 位号 + 18 功能/极性/引脚/版本标注），统一 `0°`/`90°` 朝向、底层镜像、0 压焊盘、0 压过孔、0 文字重叠

---

## 设计预览

### 1. 原理图（A3 分模块规范排版）
![原理图](docs/Schematic_ESP32-S3-Band-V2.0.png)

### 2. 双面丝印与布局预览
| 顶面（Top / Layer 3） | 贴肤底面（Bottom / Layer 4 镜像） |
| :---: | :---: |
| ![Top Silkscreen](docs/preview_silkscreen_top.png) | ![Bottom Silkscreen](docs/preview_silkscreen_bottom.png) |

### 3. 交互式 8 层 3D 爆炸视图
下载或克隆仓库后，直接用浏览器离线打开 [`docs/exploded_view.html`](docs/exploded_view.html)，支持：
- 爆炸间距滑块（`0%` 贴合 ↔ `100%` 展开）
- 拖拽 360° 旋转与滚轮缩放（可翻转至「贴肤底面」正向查看底面丝印与 `MAX30102`）
- 单层独立透视与悬停查看全部 58 个器件参数

---

## 目录结构

```text
ESP32-S3-Smart-Health-Wristband-Hardware/
├── source/
│   └── ESP32-S3-Smart-Health-Wristband.epro2   # 嘉立创EDA专业版工程源文件（原理图 + PCB）
├── manufacturing/
│   ├── Gerber_ESP32-S3-Band-V2.0.zip           # 嘉立创 4 层板直接下单 Gerber
│   ├── BOM_ESP32-S3-Band-V2.0.csv              # SMT 物料清单（CSV，含 LCSC 编号）
│   ├── BOM_ESP32-S3-Band-V2.0.xlsx             # SMT 物料清单（Excel）
│   └── CPL_ESP32-S3-Band-V2.0.csv              # SMT 贴片坐标文件（单位：mm）
├── 3d/
│   └── PCB_ESP32-S3-Band-V2.0.step             # 3D STEP 结构模型（用于表壳设计）
└── docs/
    ├── Schematic_ESP32-S3-Band-V2.0.pdf        # 原理图 PDF
    ├── Schematic_ESP32-S3-Band-V2.0.png        # 原理图高清 PNG
    ├── Schematic_ESP32-S3-Band-V2.0.svg        # 原理图矢量 SVG
    ├── PCB_ESP32-S3-Band-V2.0.pdf              # PCB 工程图纸 PDF
    ├── preview_silkscreen_top.png              # 顶面丝印预览
    ├── preview_silkscreen_bottom.png           # 底面丝印预览
    └── exploded_view.html                      # 离线交互式 8 层 3D 爆炸视图
```

---

## 关键器件清单（LCSC 现货）

全部 58 颗贴片元器件（阻容已归一化为 0603 标准料号），完整清单见 [`manufacturing/BOM_ESP32-S3-Band-V2.0.csv`](manufacturing/BOM_ESP32-S3-Band-V2.0.csv)：

| 位号 | 型号 / 规格 | 功能说明 | LCSC 编号 | 所在面 |
| :--- | :--- | :--- | :--- | :---: |
| `U1` | `ESP32-S3-MINI-1-N8` | 主控模组（Wi-Fi / BLE 5 / 8MB Flash） | `C2913206` | Top |
| `U2` | `MAX30102EFD+T` | 心率 / 血氧 PPG 光学传感器 | `C6454833` | Bottom |
| `U3` | `MPU-6500` | 6 轴加速度 / 陀螺仪（I2C `0x68`） | `C50278` | Top |
| `U4` | `TP4054` | 单节锂电线性充电 IC（213mA） | `C5137090` | Top |
| `U5` | `ME6211C33M5G-N` | 3.3V 500mA 系统 LDO | `C82942` | Top |
| `U6` | `ME6211C18M5G-N` | 1.8V 300mA PPG 专用 LDO | `C236671` | Top |
| `U7` | `USBLC6-2SC6` | USB 差分线 ESD 保护 | `C7519` | Top |
| `Q1` | `AO3401A` | P-MOS 电源路径无缝切换 | `C15127` | Top |
| `D2` | `1N5819WS` | 肖特基二极管（40V 1A） | `C191023` | Top |
| `Q2` | `2N7002` | 屏幕背光 PWM 调光 N-MOS | `C8545` | Top |
| `J1` | `TYPE-C-31-M-12` | 16P USB-C 接口（原生烧录 + 充电） | `C165948` | Top |
| `J2` | `HC-FPC-0.5-15P-FH10` | 15P 0.5mm 下接翻盖 FPC 座（屏幕+触摸） | `C49166960` | Top |
| `J3` | `HC-SH1.0-2PLT` | 3.7V LiPo 电池座（Pin1=`+`，Pin2=`-`） | `C53454627` | Top |
| `J4` | `SM04B-SRSS-TB(LF)(SN)` | 4P UART0 调试口（`3V TX RX G`） | `C160404` | Top |
| `SW1 / SW2` | `SKRKAEE020` | `BOOT (GPIO0)` / `RST` 贴片轻触键 | `C115357` | Top |
| `SW3` | `MSK12C02G20-B` | 总电源拨动开关（`ON` / `OFF`） | `C22435662` | Top |

---

## 嘉立创打板与 SMT 推荐参数

1. **PCB 打板**：直接上传 `manufacturing/Gerber_ESP32-S3-Band-V2.0.zip`
   - 层数：**4 层板**（推荐层压结构 `JLC04161H-7628` 或可穿戴减薄 `1.0mm` 板厚）
   - 最小线宽/线距：满足嘉立创 4 层板免费标准工艺（≥4mil / 0.102mm，最小过孔 0.20mm / 0.45mm）
   - 表面处理：建议 **沉金（ENIG）**（更利于 QFN-24 `MPU-6500`、LGA `ESP32-S3-MINI-1` 及 `0.5mm` FPC 座焊接）
2. **SMT 贴片**：上传 `manufacturing/BOM_ESP32-S3-Band-V2.0.csv` 与 `manufacturing/CPL_ESP32-S3-Band-V2.0.csv`
   - 需选择**双面贴片**（Top 44 颗 + Bottom 14 颗 `MAX30102` 光学面）
   - 焊接完成首次上电前，建议先确认 `SW3` 处于 `OFF` 档，接 USB 后再拨至 `ON` 测 `3V3_SYS` 与 `1V8_PPG` 电压。
