## はじめに

SNTP クラスのメソッドについては，[[Class_SNTP]] を参照されたい．


## NTP サーバからの時刻取得

```ruby
wlan = WLAN.new('STA')

# connect
wlan.connect("essid", "pass")

# SNTP
time = SNTP.new()

puts "現在時刻:"
puts time.datetime

sleep 10

loop do
  puts "時刻更新"
  time.read()
  puts time.datetime
  #p time.year, time.mon, time.mday, time.wday, time.hour, time.min, time.sec

  sleep 10
end
```