## 利用の手順

menuconfig で ESP-EYE を有効にする．

```
$ make menuconfig

+ mrubyc-esp32 Configuration   
  + [*] USE ESP-EYE CAMERA (idf.py add-dependency "espressif/esp32-camera")

+ Component config
  + ESP PSRAM 
    + [*] Support for external, SPI-connected RAM

+ Component config
  + Wi‑Fi
    + [ ] WiFi IRAM speed optimization  <-- チェックを外す
    + [ ] WiFi RX IRAM speed optimization  <-- チェックを外す
```

上記の操作を行った設定ファイルがディレクトリ内にあるので，menuconfig を行う代わりに，それをコピーしてもよい．

```shell
$  cp sdkconfig.camera sdkconfig
```

esp32-camera を有効にする

```shell
$ idf.py add-dependency "espressif/esp32-camera"
```

いったん clean してから make して ESP-EYE に書き込む

```shell
$ make clean
$ make flash spiffs monitor
```

