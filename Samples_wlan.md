## Wi-Fi の接続

mrblib/master.rb を以下のように編集する．HTTPClient の引数に適当な URL を与え, その URL が make monitor で表示されることを確認する.

```ruby
wlan = WLAN.new('STA')
wlan.active(true)

# scan
wlan.scan

# connection
wlan.connect("BFW6K-G-1DF00", "v7fykw68sebv")

HTTPClient.init("http://www.gfd-dennou.org/")
HTTPClient.invoke()
HTTPClient.cleanup()

while true
  # メインループ
  puts wlan.ifconfig
  puts wlan.config('ip')
  puts wlan.config('mac')

  # WiFiの接続が切れたときに自動的に際接続する
  if( ! wlan.is_connected? )
    puts 'start reconnect....'
    wlan.connect("BFW6K-G-1DF00", "v7fykw68sebv")
    while true
      if( wlan.is_connected? )
        break
      end
      sleep 1
    end
  end
  sleep 1
end
```

コンパイルと実行を行う.
```
$ make spiffs
```

モニタ出力を確認する場合は，以下のコマンドを実行する．Ctrl-a k で終了できる．
```
$ screen /dev/ttyUSB0 115200
```