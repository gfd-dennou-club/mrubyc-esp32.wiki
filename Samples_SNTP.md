
## NTP サーバからの時刻取得

```ruby
sleep 0.1
wlan = WLAN.new('STA')
wlan.active(true)

# connect
wlan.connect("essid", "pass")

# SNTP
time = SNTP.new()

# 表示
puts "現在時刻:"
puts sprintf("%04d-%02d-%02d %02d:%02d:%02d", time.year, time.mon, time.mday, time.hour, time.m\
in, time.sec)
```

コンパイルと実行を行う.
```
$ make spiffs
```

モニタ出力を確認する場合は，以下のコマンドを実行する．Ctrl-a k で終了できる．
```
$ screen /dev/ttyUSB0 115200
```


コンパイルと実行を行う.
```
$ make spiffs
```

モニタ出力を確認する場合は，以下のコマンドを実行する．Ctrl-a k で終了できる．
```
$ screen /dev/ttyUSB0 115200
```