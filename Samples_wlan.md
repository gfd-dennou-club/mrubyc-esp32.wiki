## はじめに

WLAN クラスのメソッドについては，[[Class_WLAN]] を参照されたい．


## Wi-Fi の接続

mrblib/master.rb を以下のように編集する．make monitor でネットワークパラメタが表示されることを確認する.

```ruby
wlan = WLAN.new('STA', WLAN::ACTIVE)
wlan.connect("essid", "pass")

# ネットワークパラメタを定期的に表示
puts wlan.ifconfig
puts wlan.config('ip')
puts wlan.config('mac')

# Web ページ表示
wlan.invoke( "http://www.gfd-dennou.org/" )
```

コンパイルと実行を行う.
```
$ make spiffs
```

モニタ出力を確認する場合は，以下のコマンドを実行する．Ctrl-a k で終了できる．
```
$ screen /dev/ttyUSB0 115200
```
