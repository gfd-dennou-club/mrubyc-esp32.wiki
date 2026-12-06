# M5シリーズの内蔵機器とM5Unified対応状況

## 表記について

- `GPIO`：ボタン、LED、赤外線LED、電源制御など
- `PWM・LED`：PWM制御機器、ブザー、バックライト、WS2812/SK6812など
- `ADC`：ESP32のADC入力または電源管理ICのADC
- `I2C`：`機器名（SDA / SCL、アドレス）`
- `SPI`：`機器名（MOSI / MISO / SCK / CS / DC / RST）`
- `I2S・PDM等`：I2Sスピーカー、PDMマイク、カメラなど

**太字の機器**は、M5Unifiedの共通APIから制御できる機器を示します。


> [!NOTE]
> 太字は、個々のICを直接操作するという意味ではなく、M5Unifiedの共通APIを介して、その機能を利用できることを示します。
>
> 例えば、AXP192やAXP2101の全レジスタを直接操作できるとは限りませんが、電源、充電、バッテリー電圧などの機能を`M5.Power`から利用できます。

> [!NOTE]
> microSD、GROVEポート、一般GPIO、ADC、赤外線LED、RS-485、USB Hostなどは、通常はESP-IDF、Arduino API、または個別のライブラリを使用します。

> [!WARNING]
> 同じ製品名でも、製造時期やハードウェアリビジョンにより、IMU、LCD、USB-UART ICなどが変更されていることがあります。

---

# Coreシリーズ

| 機種 | GPIO | PWM・LED | ADC | I2C | SPI | I2S・PDM等 |
|---|---|---|---|---|---|---|
| M5Stack Basic | **ボタンA: GPIO39**<br>**ボタンB: GPIO38**<br>**ボタンC: GPIO37** | **スピーカー: GPIO25**<br>**LCDバックライト: GPIO32** | 外部ADC候補: GPIO35、GPIO36 | **IP5306電源管理IC: SDA 21 / SCL 22 / `0x75`**<br>GROVE Port A: SDA 21 / SCL 22 | **LCD ILI9342C: MOSI 23 / MISO 19 / SCK 18 / CS 14 / DC 27 / RST 33**<br>microSD: MOSI 23 / MISO 19 / SCK 18 / CS 4 | なし |
| M5Stack Gray | **ボタンA: GPIO39**<br>**ボタンB: GPIO38**<br>**ボタンC: GPIO37** | **スピーカー: GPIO25**<br>**LCDバックライト: GPIO32** | 外部ADC候補: GPIO35、GPIO36 | **MPU6886 IMU: SDA 21 / SCL 22 / `0x68`**<br>**BMM150磁気センサー: SDA 21 / SCL 22 / `0x10`**<br>**IP5306電源管理IC: SDA 21 / SCL 22 / `0x75`**<br>GROVE Port A: SDA 21 / SCL 22 | **LCD ILI9342C: MOSI 23 / MISO 19 / SCK 18 / CS 14 / DC 27 / RST 33**<br>microSD: MOSI 23 / MISO 19 / SCK 18 / CS 4 | なし |
| M5Stack GO | **ボタンA: GPIO39**<br>**ボタンB: GPIO38**<br>**ボタンC: GPIO37** | **スピーカー: GPIO25**<br>**LCDバックライト: GPIO32**<br>SK6812 RGB LED | 外部ADC候補: GPIO35、GPIO36 | **MPU6886またはSH200Q IMU: SDA 21 / SCL 22**<br>**IP5306電源管理IC: SDA 21 / SCL 22 / `0x75`**<br>GROVE Port A: SDA 21 / SCL 22 | **LCD ILI9342C: MOSI 23 / MISO 19 / SCK 18 / CS 14 / DC 27 / RST 33**<br>microSD: MOSI 23 / MISO 19 / SCK 18 / CS 4 | なし |
| M5Stack Fire | **ボタンA: GPIO39**<br>**ボタンB: GPIO38**<br>**ボタンC: GPIO37** | **スピーカー: GPIO25**<br>**LCDバックライト: GPIO32**<br>SK6812 RGB LED×10: GPIO15 | アナログマイク: GPIO34<br>外部ADC候補: GPIO35、GPIO36 | **MPU6886またはSH200Q IMU: SDA 21 / SCL 22**<br>**BMM150磁気センサー: SDA 21 / SCL 22 / `0x10`**<br>**IP5306電源管理IC: SDA 21 / SCL 22 / `0x75`**<br>GROVE Port A: SDA 21 / SCL 22 | **LCD ILI9342C: MOSI 23 / MISO 19 / SCK 18 / CS 14 / DC 27 / RST 33**<br>microSD: MOSI 23 / MISO 19 / SCK 18 / CS 4 | アナログMEMSマイク: GPIO34 |
| M5Stack Core2 | **電源ボタン**<br>振動モーター: AXP192制御 | **LCDバックライト: AXP192制御**<br>振動モーター: AXP192 LDO3 | **バッテリー・電源監視: AXP192内蔵ADC** | **AXP192電源管理IC: SDA 21 / SCL 22 / `0x34`**<br>**MPU6886 IMU: SDA 21 / SCL 22 / `0x68`**<br>**BM8563 RTC: SDA 21 / SCL 22 / `0x51`**<br>**FT6336UタッチIC: SDA 21 / SCL 22 / `0x38`**<br>GROVE Port A: SDA 32 / SCL 33 | **LCD ILI9342C/E: MOSI 23 / MISO 38 / SCK 18 / CS 5 / DC 15**<br>microSD: MOSI 23 / MISO 38 / SCK 18 / CS 4 | **PDMマイク: CLK 0 / DATA 34**<br>**I2Sスピーカー: BCLK 12 / LRCK 0 / DATA 2** |
| M5Stack Tough | **タッチパネル**<br>RS-485: RX 27 / TX 19 | **LCDバックライト: AXP192制御** | 外部ADC: GPIO35、GPIO36<br>**電源監視: AXP192内蔵ADC** | **AXP192電源管理IC: SDA 21 / SCL 22 / `0x34`**<br>**BM8563 RTC: SDA 21 / SCL 22 / `0x51`**<br>**CHSC6540タッチIC: SDA 21 / SCL 22 / `0x2E`**<br>外部Port A: SDA 32 / SCL 33 | **LCD ILI9342C: MOSI 23 / MISO 38 / SCK 18 / CS 5 / DC 15**<br>microSD: MOSI 23 / MISO 38 / SCK 18 / CS 4 | **PDMマイク: CLK 0 / DATA 34**<br>**I2Sスピーカー: BCLK 12 / LRCK 0 / DATA 2** |
| CoreS3 | **電源ボタン**<br>リセットボタン<br>各種電源制御 | **LCDバックライト**<br>AW9523B経由の制御 | **バッテリー・電源監視: AXP2101** | **AXP2101電源管理IC: SDA 12 / SCL 11 / `0x34`**<br>AW9523B I/Oエキスパンダ: SDA 12 / SCL 11 / `0x58`<br>**BMI270 IMU: SDA 12 / SCL 11 / `0x68`または`0x69`**<br>**BMM150磁気センサー: BMI270補助I2C経由**<br>**BM8563 RTC: SDA 12 / SCL 11 / `0x51`**<br>LTR-553ALS-WA近接・光センサー: SDA 12 / SCL 11 / `0x23`<br>GROVE: SDA 2 / SCL 1 | **LCD ILI9342C/E: MOSI 37 / SCK 36 / CS 3 / DC 35**<br>microSD | GC0308カメラ<br>**ES7210デュアルマイク**<br>**AW88298 I2Sアンプ・スピーカー** |
| Tab5 | **電源ボタン**<br>RS-485<br>USB Host<br>ESP32-C6無線モジュール | **LCDバックライト**<br>**スピーカーアンプ** | INA226電圧・電流監視 | **BMI270 IMU: SDA 31 / SCL 32 / 通常`0x68`**<br>**RX8130CE RTC: SDA 31 / SCL 32 / `0x32`**<br>INA226: 内部I2C / 一般に`0x40`<br>GROVE: SDA 53 / SCL 54 | microSD | **MIPI-DSI LCD**<br>MIPI-CSI SC2356カメラ<br>**ES8388音声コーデック**<br>**ES7210デュアルマイク** |

## CoreシリーズのI2Cバス構成

| 機種 | 内部I2C | 外部GROVE I2C | 同じ物理バス |
|---|---|---|---|
| M5Stack Basic | SDA 21 / SCL 22 | SDA 21 / SCL 22 | **はい** |
| M5Stack Gray | SDA 21 / SCL 22 | SDA 21 / SCL 22 | **はい** |
| M5Stack GO | SDA 21 / SCL 22 | SDA 21 / SCL 22 | **はい** |
| M5Stack Fire | SDA 21 / SCL 22 | SDA 21 / SCL 22 | **はい** |
| M5Stack Core2 | SDA 21 / SCL 22 | SDA 32 / SCL 33 | いいえ |
| M5Stack Tough | SDA 21 / SCL 22 | SDA 32 / SCL 33 | いいえ |
| CoreS3 | SDA 12 / SCL 11 | SDA 2 / SCL 1 | いいえ |
| Tab5 | SDA 31 / SCL 32 | SDA 53 / SCL 54 | いいえ |

---

# Stickシリーズ

| 機種 | GPIO | PWM・LED | ADC | I2C | SPI | I2S・PDM等 |
|---|---|---|---|---|---|---|
| M5StickC | **ボタンA: GPIO37**<br>**ボタンB: GPIO39**<br>赤外線LED: GPIO9<br>赤色LED: GPIO10 | **LCDバックライト: GPIO32またはAXP192制御** | マイク: GPIO34<br>外部ADC: GPIO36<br>**電源監視: AXP192内蔵ADC** | **MPU6886またはSH200Q IMU: SDA 21 / SCL 22**<br>**BM8563 RTC: SDA 21 / SCL 22 / `0x51`**<br>**AXP192電源管理IC: SDA 21 / SCL 22 / `0x34`** | **LCD ST7735S: MOSI 15 / SCK 13 / CS 5 / DC 23 / RST 18** | **PDMマイク: CLK 0 / DATA 34** |
| M5StickC Plus | **ボタンA: GPIO37**<br>**ボタンB: GPIO39**<br>赤外線LED: GPIO9 | **LCDバックライト: GPIO32またはAXP192制御** | マイク: GPIO34<br>外部ADC: GPIO36<br>**電源監視: AXP192内蔵ADC** | **MPU6886 IMU: SDA 21 / SCL 22 / `0x68`**<br>**BM8563 RTC: SDA 21 / SCL 22 / `0x51`**<br>**AXP192電源管理IC: SDA 21 / SCL 22 / `0x34`** | **LCD ST7789V2: MOSI 15 / SCK 13 / CS 5 / DC 14 / RST 12** | **PDMマイク: CLK 0 / DATA 34** |
| M5StickC Plus2 | **ボタンA: GPIO37**<br>**ボタンB: GPIO39**<br>**ボタンC: GPIO35**<br>赤外線LED・赤色LED: GPIO19 | **パッシブブザー: GPIO2**<br>**LCDバックライト: GPIO27** | マイク: GPIO34<br>外部ADC候補: GPIO36 | **MPU6886 IMU: SDA 21 / SCL 22 / `0x68`**<br>**BM8563 RTC: SDA 21 / SCL 22 / `0x51`**<br>外部HY2.0-4P: GPIO32 / GPIO33 | **LCD ST7789V2: MOSI 15 / SCK 13 / CS 5 / DC 14 / RST 12** | **PDMマイク: CLK 0 / DATA 34** |
| StickS3 | **ボタン**<br>赤外線LED<br>電源制御 | **LCDバックライト**<br>**ブザーまたはスピーカー** | **バッテリー監視** | **内部IMU・RTC・電源管理機器: SDA 47 / SCL 48**<br>外部I2C: SDA 9 / SCL 10 | **LCD** | **マイク・音声出力** |

## StickシリーズのI2Cバス構成

| 機種 | 内部I2C | 外部ポート | 同じ物理バス |
|---|---|---|---|
| M5StickC | SDA 21 / SCL 22 | GPIO32 / GPIO33 | いいえ |
| M5StickC Plus | SDA 21 / SCL 22 | GPIO32 / GPIO33 | いいえ |
| M5StickC Plus2 | SDA 21 / SCL 22 | GPIO32 / GPIO33 | いいえ |
| StickS3 | SDA 47 / SCL 48 | SDA 9 / SCL 10 | いいえ |

---

# ATOMシリーズ

| 機種 | GPIO | PWM・LED | ADC | I2C | SPI | その他 |
|---|---|---|---|---|---|---|
| ATOM Lite | **ボタン: GPIO39**<br>赤外線LED: GPIO12 | SK6812 RGB LED: GPIO27 | 外部ADC対応GPIO | 基板内I2C配線: SDA 25 / SCL 21<br>GROVE: SDA 26 / SCL 32 | なし | USB-UART |
| ATOM Matrix | **ボタン: GPIO39**<br>赤外線LED: GPIO12 | WS2812C RGB LED×25: GPIO27 | 外部ADC対応GPIO | **MPU6886 IMU: SDA 25 / SCL 21 / `0x68`**<br>GROVE: SDA 26 / SCL 32 | なし | USB-UART |
| ATOM Echo | **ボタン**<br>RGB LED | RGB LED | 外部ADC対応GPIO | GROVE拡張用 | なし | **MEMSマイク**<br>**I2Sアンプ・スピーカー** |
| AtomS3 Lite | **プログラマブルボタン**<br>赤外線LED | WS2812B RGB LED | 外部ADC対応GPIO | GROVE: SDA 2 / SCL 1 | なし | USB Serial/JTAG |
| AtomS3 | **プログラマブルボタン**<br>赤外線LED | **LCDバックライト: GPIO16**<br>推奨PWM周波数: 500 Hz | 外部ADC対応GPIO | **MPU6886 IMU: SDA 38 / SCL 39 / `0x68`**<br>GROVE: SDA 2 / SCL 1 | **LCD GC9107: MOSI 21 / SCK 17 / CS 15 / DC 33 / RST 34** | USB Serial/JTAG |
| AtomS3R | **ボタン: GPIO41**<br>赤外線LED: GPIO47 | **LCDバックライト: GPIO48**<br>LP5562 RGB LEDドライバ | 外部ADC対応GPIO | **BMI270 IMU: SDA 45 / SCL 0 / `0x68`**<br>**BMM150磁気センサー: BMI270補助I2C経由**<br>LP5562: SDA 45 / SCL 0<br>GROVE: SDA 2 / SCL 1 | **LCD ST7735: MOSI 21 / SCK 15 / CS 14 / DC 42** | USB OTG<br>USB Serial/JTAG |
| AtomS3R-CAM | 赤外線LED: GPIO47<br>カメラ電源: GPIO18 | なし | 外部ADC対応GPIO | **BMI270 IMU: SDA 45 / SCL 0 / `0x68`**<br>**BMM150磁気センサー: BMI270補助I2C経由**<br>GC0308制御: SDA 12 / SCL 9<br>GROVE: SDA 2 / SCL 1 | なし | GC0308パラレルカメラ |

## ATOMシリーズのI2Cバス構成

| 機種 | 内部I2C | GROVE I2C | 同じ物理バス |
|---|---|---|---|
| ATOM Lite | SDA 25 / SCL 21 | SDA 26 / SCL 32 | いいえ |
| ATOM Matrix | SDA 25 / SCL 21 | SDA 26 / SCL 32 | いいえ |
| AtomS3 Lite | 内蔵I2C機器なし | SDA 2 / SCL 1 | 該当なし |
| AtomS3 | SDA 38 / SCL 39 | SDA 2 / SCL 1 | いいえ |
| AtomS3R | SDA 45 / SCL 0 | SDA 2 / SCL 1 | いいえ |
| AtomS3R-CAM | SDA 45 / SCL 0<br>カメラ制御: SDA 12 / SCL 9 | SDA 2 / SCL 1 | いいえ |

---

# Cardputerシリーズ

| 機種 | GPIO | PWM・LED | ADC | I2C | SPI | I2S・PDM等 |
|---|---|---|---|---|---|---|
| Cardputer | **キーボード選択: GPIO7 / 6 / 5 / 4 / 3 / 15 / 13**<br>**キーボード読取: GPIO11 / 9 / 8**<br>赤外線LED: GPIO44<br>RGB LED: GPIO21 | **LCDバックライト: GPIO38** | バッテリー電圧: GPIO10 | GROVE: SDA 2 / SCL 1 | **LCD ST7789V2: MOSI 35 / SCK 36 / CS 37 / DC 34 / RST 33**<br>microSD: MOSI 14 / MISO 39 / SCK 40 / CS 12 | **PDMマイク: DATA 46 / CLK 43**<br>**I2Sスピーカー: BCLK 41 / DATA 42 / LRCLK 43** |
| Cardputer v1.1 | **キーボード選択: GPIO7 / 6 / 5 / 4 / 3 / 15 / 13**<br>**キーボード読取: GPIO11 / 9 / 8**<br>赤外線LED: GPIO44<br>RGB LED・電源制御 | **LCDバックライト: GPIO38** | バッテリー電圧: GPIO10 | GROVE: SDA 2 / SCL 1 | **LCD ST7789V2: MOSI 35 / SCK 36 / CS 37 / DC 34 / RST 33**<br>microSD: MOSI 14 / MISO 39 / SCK 40 / CS 12 | **PDMマイク: DATA 46 / CLK 43**<br>**I2Sスピーカー: BCLK 41 / DATA 42 / LRCLK 43** |

## CardputerシリーズのI2Cバス構成

| 機種 | 内部I2C | GROVE I2C | 備考 |
|---|---|---|---|
| Cardputer | 主要な内蔵I2C機器なし | SDA 2 / SCL 1 | 外部I2C用 |
| Cardputer v1.1 | 主要な内蔵I2C機器なし | SDA 2 / SCL 1 | 外部I2C用 |

---

# M5Unifiedの対応範囲

## M5Unifiedから直接利用できる主な機能

| 機能 | API | 対象例 |
|---|---|---|
| ディスプレイ | `M5.Display` | ILI9342、ST7789、GC9107など |
| タッチ | `M5.Touch` | FT6336U、CHSC6540など |
| ボタン | `M5.BtnA`、`M5.BtnB`、`M5.BtnC`、`M5.BtnPWR` | 本体ボタン、電源ボタン |
| IMU | `M5.Imu` | MPU6886、SH200Q、BMI270など |
| 磁気センサー | `M5.Imu` | BMM150など |
| RTC | `M5.Rtc` | BM8563、RX8130CEなど |
| 電源管理 | `M5.Power` | IP5306、AXP192、AXP2101など |
| スピーカー | `M5.Speaker` | 内蔵スピーカー、I2Sアンプ |
| ブザー | `M5.Buzzer` | パッシブブザー、対応スピーカー |
| マイク | `M5.Mic` | PDMマイク、I2Sマイク |
| キーボード | `M5.Keyboard`など | Cardputerのキーボード |

## 個別のAPIまたは別ライブラリが必要な機器

以下は、原則としてM5Unifiedの中心的な共通APIの対象外です。

- microSDカード
- GROVEポートへ接続した外部センサー
- 一般GPIO
- 汎用ADC
- 赤外線LED
- WS2812、SK6812などのRGB LED
- RS-485
- USB Host
- カメラ
- INA226などの電力モニター
- LTR-553ALS-WAなどの近接・環境光センサー
- AW9523BなどのI/Oエキスパンダを直接操作する機能

これらは、ESP-IDFのドライバ、専用コンポーネント、または機器別ライブラリを使用します。

---

# I2Cバス共有上の注意

M5Unifiedが対応する内蔵IMU、RTC、電源管理IC、タッチICなどは、M5Unifiedの初期化時に内部I2Cバスを使用します。

特に以下の機種では、内部I2CとGROVE Port Aが同じ物理バスです。

- M5Stack Basic
- M5Stack Gray
- M5Stack GO
- M5Stack Fire

```text
内部I2C:
  SDA = GPIO21
  SCL = GPIO22

GROVE Port A:
  SDA = GPIO21
  SCL = GPIO22