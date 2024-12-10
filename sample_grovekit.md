# GROVE スターターキットの利用

##  はじめに
Grove とは，seeed 社が提供するモジュール化されたシステムであり，コネクタが共通化されていることが大きな特徴である．
試しに何か作ってみるときには，配線やケーブルの心配をしなくて良いので，Grove は大変便利である．
このページでは，GROVE スターターキット ([[https://www.switch-science.com/products/7103]]) の各機器を mruby/c で利用してみる．

## GPIO 

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで GPIO 信号を扱うように作られている．
GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい．
なお，GROVE のタクトスイッチは，スイッチを押したときに 1 が戻るような回路になっている．もし，通常のマイコン接続のように，タクトスイッチを押したときに 0 が戻るようにしたいなら，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を適当な GPIO 端子に接続すればよい．

このセクションで挙げているセンサー群の使い方は，[[GPIO のサンプル|Samples_GPIO]]と同じである．

![image](https://github.com/user-attachments/assets/b842f4ef-4a15-42ee-a415-66cf092298cd) (LED, OUT)

![image](https://github.com/user-attachments/assets/fba47617-2614-4c7f-b951-befb91631b5d) (ミニファン, OUT, 1 秒間隔で ON/OFF は無理．ON/OFF の間隔は数秒程度にする必要あり)

![image](https://github.com/user-attachments/assets/062371f6-3850-47cb-b95b-4b33b5f21287) (リレー, OUT)

![image](https://github.com/user-attachments/assets/0e26b7cf-1eef-465d-8a98-5dc64557e7fc) (タクトスイッチ, IN，PULL_UP 必要)

![image](https://github.com/user-attachments/assets/526f8d2f-38fc-4159-9ec4-5b7316fb56d3) (モーションセンサー，IN, PULL_UP 不要)


## PWM

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで PWM 信号を扱うように作られている．
GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい．

このセクションで挙げているセンサー群の使い方は，[[PWM のサンプル|Samples_PWM]]と同じである．また，前述の GPIO (入力) で挙げたセンサー群も PWM でも扱うことができる．

![image](https://github.com/user-attachments/assets/eacc01d2-d0b0-4f50-871e-8dad70ce39f7) (ブザー)

![image](https://github.com/user-attachments/assets/fea72aff-fcbe-4ee1-b911-fa357bc3e607) (サーボモータ)

なお，前述の GPIO のセクションで挙げた機器も PWM 機能を使って動作させられることに注意されたい．

## ADC 

GROVE コネクタには端子が 4 つあるが，ADC 機能を使う場合は VCC，GND，SIG につながるピンをつなげればよい． 例えば，ブザーを松江高専の実習ボードにつなぐ場合は，以下のように，GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブルを一番端の GND 端子に，赤ケーブルを GND の隣の 3.3V 端子に，SIG の黄色ケーブルを適当な空いている GPIO 端子に接続すればよい．

このセクションで挙げているセンサー群の使い方は，[[ADC のサンプル|Samples_ADC]]と同じである．

![image](https://github.com/user-attachments/assets/7a37896a-3626-4851-bbd1-d7e9866f3329) (回転角速度センサ)

![image](https://github.com/user-attachments/assets/d5186132-2654-4d3e-b9de-a37dbae8ef30) (サウンドセンサ)

![image](https://github.com/user-attachments/assets/7298a9af-f396-4730-820a-7822b0be7290) (ライトセンサ)

## I2C

キットに含まれる LCD は，[[ライブラリ mrubyc-gem-aqm0802a|https://github.com/gfd-dennou-club/mrubyc-gem-aqm0802a/]]を利用すればよい．
この LCD  は松江高専の実習ボードに搭載されている LCD と中身は同じである．

![image](https://github.com/user-attachments/assets/7d6d0a5f-4341-47ac-9ee1-4ed1322f2378)



## 接続例

<img src="https://github.com/user-attachments/assets/0033a373-4227-44de-acb6-00ece83b260c" width=400>

![image](https://github.com/user-attachments/assets/f6427062-92c9-460e-accd-5160fe3f2588)


## 備考
- RGB LED (WS2813 mini) → 対応中
- Temperature & Humidity Sensor → 今のところ mruby/c での対応予定なし

![image](https://github.com/user-attachments/assets/3b66c224-0253-4510-a777-ecb00ce39fd4) (モーションセンサー, IN, 常に 1 が戻る？ 動作が安定しない)
