# WiFi 注意事項

起動時に AP に接続する必要があることに注意．

## サンプル１

* 起動時に AP に接続できないと，それ以降のコードは実行されない．
  * マルチタスクなプログラムを書いてもその状況は変わらない．

```
wlan = WLAN.new
wlan.connect("SSID", "PASS")

puts "Hello"   # <-- WiFi につながらないと，この行は実行されない
```

## サンプル２

* 一度 AP に接続していれば，AP の電波が届かない状態になってもしないと，プログラムが実行され続ける．
* 再び AP の電波が届くようになれば自動的に AP に再接続する．

### master.rb の例
```
#I2C 初期化
i2c = I2C.new()

# LCD 初期化
lcd = AQM0802A.new(i2c)

num = 0
p "OK"
loop do

  lcd.clear
  lcd.cursor(0, 0)
  lcd.write_string("Hello?! ")
  lcd.cursor(0, 1)
  lcd.write_string(num.to_s)
  num += 1

  sleep 1
end
```

### slave.rb の例
```
wlan = WLAN.new
wlan.connect("SSID", "PASS")

puts "ifconfig: #{wlan.ifconfig}"
puts "mac: #{wlan.mac}"
puts "ip: #{wlan.ip}"

loop do
  if ( wlan.connected? ) #通信が確立していたら
    puts "Connection OK"
    # break
  end
  sleep 1
end
```


