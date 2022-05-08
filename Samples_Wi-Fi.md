## Wi-Fi の接続

mrblib/master.rb を以下のように編集する．HTTPClient の引数に適当な URL を与え, その URL が make monitor で表示されることを確認する.

```
1  WiFi.init()
2  WiFi.setup_psk("ssid", "password")    #SSID, パスフレーズを入力すること
3  WiFi.start()
4  sleep 3
5 
6  HTTPClient.init("http://www.gfd-dennou.org/") # URL 指定
7  HTTPClient.invoke()                           # URLにアクセス
8  HTTPClient.cleanup()                          # clean up
```

コンパイルと実行を行う.
```
$ make spiffs
```

モニタ出力を確認する場合は，以下のコマンドを実行する．Ctrl-a k で終了できる．
```
$ screen /dev/ttyUSB0 115200
```