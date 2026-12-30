# ELRS 2.4G 10CH + ICM-42688-P Gyro Receiver (`elrs_gyro_10ch`)

基於 **ESP32-PICO-D4**、**Ebyte E28-2G4M20S（SX1281 + PA/LNA 20 dBm）** 與 **TDK InvenSense ICM-42688-P** 6 軸 IMU 的 10 通道 2.4 GHz ExpressLRS 接收機硬體設計（KiCad 10，4 層板、單面貼片）。

![3D Isometric Render](elrs_gyro_10ch_3d_iso.png)
![3D Top Render](elrs_gyro_10ch_3d_top.png)

---

## 硬體規格

| 項目 | 規格 |
| :--- | :--- |
| **PCB 規格** | `64 × 46 mm`、4 層板（`F.Cu / In1.Cu(GND) / In2.Cu(3V3) / B.Cu`）、1.6 mm FR4（建議疊構 `JLC04161H-7628` 以匹配 0.30 mm 50 Ω 微帶線） |
| **主控 MCU** | `U1` — Espressif **ESP32-PICO-D4**（QFN-48，內建 4 MB Flash 與 40 MHz 晶振），含 2.4 GHz Wi-Fi 晶片天線 `ANT1`（`RFANT3216120A5T`） |
| **2.4 GHz 射頻模組** | `U2` — **Ebyte E28-2G4M20S**（SX1281 + PA/LNA，20 dBm），模組天線貼齊上緣並四層全挖空禁銅，支援板載天線或切換 IPEX 外接天線 |
| **6 軸陀螺儀 / 加速度計** | `U3` — **TDK ICM-42688-P**（LGA-14 `3.0×2.5 mm`，I²C 位址 `0x68`，`INT1` 接至 `GPIO37`）；封裝與腳位同時 Pin-to-Pin 相容 `ICM-42670-P` 與 `ICM-42605` |
| **主電源降壓** | `U4` — **Diodes AP63203WU-7**（固定 3.3V / 2A、輸入 3.8V–32V，Pin-to-Pin 相容車規版 `AP63203QWU-7`），輸入端具 `B5819W` 防反接保護與 `470 µF / 16V` 儲能電容（板載電容耐壓 16V，適用 5V–8.4V BEC 或 2S–3S 供電） |
| **PWM 輸出** | `J1` — 10 通道標準舵機 3×10P 2.54 mm 彎排針，每路串接 `220 Ω` 保護電阻 |
| **電壓遙測（VBAT）** | `J3` — 1×2P 外部電池電壓偵測（`100 kΩ / 10 kΩ` 11:1 分壓 + `BAT54S` 鉗位保護 → `GPIO39`，對應 `vbat_scale: 110`） |
| **燒錄 / 除錯與狀態** | `J2`（JST-SH 4P UART0）、`SW1`（`GPIO0` BOOT 按鍵）、`LED1`（`GPIO12` 紅色狀態指示燈） |

---

## GPIO 腳位分配（對應 `hardware.json`）

| 功能 | 訊號 | ESP32-PICO-D4 GPIO | 備註 |
| :--- | :--- | :--- | :--- |
| **E28 RF SPI** | `SCK / MOSI / MISO / NSS` | `IO18 / IO23 / IO34 / IO5` | SX1281 SPI 介面 |
| **E28 RF 控制** | `NRESET / DIO1 / BUSY` | `IO14 / IO35 / IO36` | 中斷與狀態腳 |
| **E28 PA/LNA** | `TX_EN / RX_EN` | `IO15 / IO2` | 收發切換控制 |
| **IMU I²C** | `SDA / SCL` | `IO21 / IO22` | 4.7 kΩ 上拉，I²C 位址 `0x68`（`AD0=GND`, `CS=3V3`） |
| **IMU 中斷** | `INT1` | `IO37` | 預留給陀螺儀韌體 Data-Ready 中斷 |
| **PWM CH1–CH10** | `CH1..CH10` | `32, 33, 25, 26, 27, 13, 4, 9, 10, 19` | 各串 `220 Ω` 限流電阻至 `J1` |
| **UART0** | `TX / RX` | `IO1 / IO3` | 接至 `J2`（JST-SH 4P） |
| **系統控制與遙測** | `BOOT / LED / VBAT` | `IO0 / IO12 / IO39` | `vbat_scale = 110` |

---

## 檔案結構

- **KiCad 設計檔**：`elrs_gyro_10ch.kicad_pro`、`elrs_gyro_10ch.kicad_sch`、`elrs_gyro_10ch.kicad_pcb`
- **專案元件庫**：`elrs_gyro_10ch_sym.kicad_sym`、`elrs_gyro_10ch.pretty/`、`sym-lib-table`、`fp-lib-table`
- **JLCPCB / 嘉立創製造檔**：
  - `elrs_gyro_10ch_gerbers.zip`（與 `gerbers/`）— 4 層 Gerber 與鑽孔檔
  - `elrs_gyro_10ch_bom.csv` — 物料清單（BOM）
  - `elrs_gyro_10ch_cpl_jlc.csv` — **已依 JLCPCB 3D SMT 預覽逐顆校正**的座標檔（CPL）
- **圖面與 3D 模型**：
  - `elrs_gyro_10ch_schematic.pdf`、`elrs_gyro_10ch_pcb_layers.pdf`
  - `elrs_gyro_10ch_pcb.step`、`elrs_gyro_10ch_pcb.glb`
  - `elrs_gyro_10ch_3d_top.png`、`elrs_gyro_10ch_3d_iso.png`、`elrs_gyro_10ch_3d_iso_rear.png`
- **ELRS 硬體定義**：`hardware.json`

---

## 生產與貼片注意事項（JLCPCB / 嘉立創）

1. **單片出貨（不拼板）**：上緣 `U2` 天線、`J2` 插座與 `ANT1` 貼近板邊，建議單片 CNC 成形，避免 V-Cut 干涉。
2. **疊構選擇**：4 層 1.6 mm 板建議選 **`JLC04161H-7628`**，頂層 `0.30 mm` `LNA_ANT` 走線阻抗接近 50 Ω。
3. **不上件零件**：
   - `C19`、`C20` 為 Wi-Fi 天線 π 匹配預留位（DNP，不貼）。
   - `J1`（3×10P 彎排針）與 `J3`（1×2P 直排針）為插件排針，建議於 SMT 頁面取消勾選、收貨後手焊。
4. **設計驗證狀態**：
   - KiCad 10 ERC：**0 Errors / 0 Warnings**
   - KiCad 10 DRC（含 Schematic Parity）：**0 Violations / 0 Unconnected / 0 Parity Warnings**
   - JLCPCB 3D SMT 預覽：所有有極性與方向性元件（`U1`、`U2`、`U3`、`J2`、`C1`、`C2`、`D1`、`D2`、`LED1`、`ANT1`）均已對齊驗證。
