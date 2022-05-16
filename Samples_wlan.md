## はじめに

WLAN クラスのメソッドについては，[[Class_WLAN]] を参照されたい．


## Wi-Fi の接続

mrblib/master.rb を以下のように編集する．make monitor でネットワークパラメタが表示されることを確認する.
(うまく動かないときは，最初に 1 秒程度の sleep を入れると良い (= "sleep 1" を入れる)

```ruby
wlan = WLAN.new('STA')
wlan.active(true)

# scan
wlan.scan

# connection
while true
  # ネットワークパラメタを定期的に表示
  puts wlan.ifconfig
  puts wlan.config('ip')
  puts wlan.config('mac')

  # Web ページ表示
  wlan.invoke( "http://www.gfd-dennou.org/" )

  # WiFiの接続が切れたときに自動的に際接続する
  if( ! wlan.is_connected? )
    puts 'start reconnect....'
    wlan.connect("essid", "pass")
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
