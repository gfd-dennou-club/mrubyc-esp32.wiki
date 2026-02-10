## はじめに

Time クラスのメソッドについては，[[Class_Time]] を参照されたい．

## 手動で時刻設定する場合．

```ruby
Time.mktime(2026,2,10,8,30,0)  #2026年2月10日 8:30:00 にセット

loop do
  puts "時刻更新"
  time = Time.now
  puts time.datetime
  p time.year, time.mon, time.mday, time.wday, time.hour, time.min, time.sec, time.msec
  sleep 10
end
```

## NTP サーバと同期する場合

```ruby
# Wi-Fi へアクセス
wlan = WLAN.new()
wlan.connect("essid", "pass")

# 同期
Time.sync_ntp("ntp.nict.jp")  
#Time.sync_ntp()  #デフォルトの NTP サーバに接続する場合はサーバ名を省略可

loop do
  puts "時刻更新"
  time = Time.now
  puts time.datetime
  p time.year, time.mon, time.mday, time.wday, time.hour, time.min, time.sec, time.msec
  sleep 10
end
```