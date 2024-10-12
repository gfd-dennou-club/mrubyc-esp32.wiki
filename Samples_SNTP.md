## はじめに

SNTP クラスのメソッドについては，[[Class_SNTP]] を参照されたい．


## NTP サーバからの時刻取得

```ruby
wlan = WLAN.new('STA')

# connect
wlan.connect("essid", "pass")

# SNTP
time = SNTP.new()

# 表示
puts "現在時刻:"
puts time.datetime
puts time.date
puts time.time

```


