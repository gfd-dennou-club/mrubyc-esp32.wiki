# M5シリーズのI2Cピン構成

M5Unifiedでは、I2Cバスを主に次の2種類に分けて管理しています。

- `In_I2C`
  - 本体内部のI2Cバス
  - IMU、RTC、電源管理IC、タッチコントローラなどに使用
- `Ex_I2C`
  - 外部I2Cバス
  - 主にGROVE Port Aへ接続

機種によっては、`In_I2C` と `Ex_I2C` が同じSDA/SCLピンを使用します。

この場合、内部デバイスとGROVE Port Aは、同じ物理I2Cバスを共有しています。

## 内部I2CとGROVE Port Aが共通の機種

次のクラシックM5Stack Core系では、内部I2CとGROVE Port Aが同じ物理バスです。

- M5Stack Basic
- M5Stack Gray
- M5Stack GO
- M5Stack Fire

## よく使われる機種の整理

| 機種・シリーズ | 内部I2C SDA/SCL | GROVE Port A SDA/SCL | 同一物理バス | 備考 |
|---|---|---|---|---|
| M5Stack Basic | SDA 21 / SCL 22 | SDA 21 / SCL 22 | **はい** | 内部I2CがPort Aにも接続されている |
| M5Stack Gray | SDA 21 / SCL 22 | SDA 21 / SCL 22 | **はい** | Basicと同系統 |
| M5Stack GO | SDA 21 / SCL 22 | SDA 21 / SCL 22 | **はい** | 内部I2CとPort Aを共有 |
| M5Stack Fire | SDA 21 / SCL 22 | SDA 21 / SCL 22 | **はい** | 内部I2CとPort Aを共有 |
| M5Stack Core2 | SDA 21 / SCL 22 | SDA 32 / SCL 33 | いいえ | 内部と外部が別バス |
| M5Stack Tough | SDA 21 / SCL 22系 | SDA 32 / SCL 33系 | 通常はいいえ | 内部と外部を分離 |
| M5StickC | SDA 21 / SCL 22系 | SDA 32 / SCL 33系 | 通常はいいえ | Port Aは別ピン |
| M5StickC Plus | SDA 21 / SCL 22系 | SDA 32 / SCL 33系 | 通常はいいえ | Port Aは別ピン |
| M5StickC Plus2 | 機種定義による | 機種定義による | 通常はいいえ | 実行時確認を推奨 |
| ATOM Lite | SDA 25 / SCL 21 | SDA 26 / SCL 32 | いいえ | 内部とGROVEを分離 |
| ATOM Matrix | SDA 25 / SCL 21 | SDA 26 / SCL 32 | いいえ | 内部とGROVEを分離 |
| ATOM Echo | 機種定義による | SDA 26 / SCL 32系 | 通常はいいえ | 音声関連デバイスにも注意 |
| AtomS3 | 機種定義による | SDA 2 / SCL 1系 | 通常はいいえ | 内部・外部は別ピン |
| AtomS3 Lite | 機種定義による | SDA 2 / SCL 1系 | 通常はいいえ | 実行時確認を推奨 |
| CoreS3 | SDA 12 / SCL 11 | SDA 2 / SCL 1 | いいえ | 内部と外部が別バス |
| StickS3 | SDA 47 / SCL 48 | SDA 9 / SCL 10 | いいえ | 内部と外部が別バス |
| Cardputer | 内部I2Cなしの定義 | SDA 2 / SCL 1 | 該当なし | 外部I2Cのみ |
| Tab5 | SDA 31 / SCL 32 | SDA 53 / SCL 54 | いいえ | 内部と外部が別バス |

> [!NOTE]
> 「SDA 21 / SCL 22系」や「機種定義による」と記載した機種は、製品リビジョンやM5Unifiedのバージョンによって定義が変わる可能性があります。
> 固定値だけに依存せず、M5Unified初期化後に実際の設定を確認してください。

