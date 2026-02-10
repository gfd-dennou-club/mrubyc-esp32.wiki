# Time

タイムゾーンの設定は，make menuconfig で行う必要がある．

```
mrubyc-esp32 Configuration  > TIME ZONE
```

## 時刻設定

### Time.mktime( year, mon, mday, hour, min, sec) 

手動で日時を設定する．曜日は内部で自動的に計算している．

例
```ruby
Time.mktime(2026,2,10,8,30,0)
```

### Time.sync_ntp ( ntp_server )

NTP サーバを使って時刻合わせをする．一度行えば，マイコンは定期的に NTP サーバと同期を取る．

例
```ruby
#Time.sync_ntp("ntp.nict.jp")  #サーバを指定する場合
Time.sync_ntp()                #デフォルトのサーバを利用する場合
```

## 時刻の取得
### now

.now メソッドを呼ぶことでインスタンスが作成される

```ruby
time = Time.now
```
## 文字列で日付を返す
### str_date 
```ruby
time.str_date #=> 2022-01-02
```
## 文字列で時刻を返す
### str_time
```ruby
time.str_time #=> 22:10:33
```
## 文字列でに日時を返す
### str_datetime
```ruby
time.str_datetime  #=>20220102221033
```
## 日時の配列を返す
### datetime
```ruby
time.datetime  #=>[2022, 1, 2, 22, 10, 33]
```

## 年 (4 桁)
### year

## 月
### mon

## 日
### mday

## 曜日
### wday

## 時
### hour

## 分
### min

## 秒
### sec

## ミリ秒
### msec


例
```ruby
puts sprintf("%04d-%02d-%02d %02d:%02d:%02d", time.year, time.mon, time.mday, time.hour, time.min, time.sec)
```
