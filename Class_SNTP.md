# SNTP

WLAN クラスでネットワーク接続することが前提

## Constructor
### sntp = SNTP.new( ) 

コンストラクタの中で，SNTP サーバへの接続と時刻取得の両方を行う．

例
```ruby
sntp = SNTP.new( mode ) 
```

## 時刻の再取得
### set
```ruby
sntp.set
```
## 文字列で日付を返す
### str_date 
```ruby
sntp.str_date #=> 2022-01-02
```
## 文字列で時刻を返す
### str_time
```ruby
sntp.str_time #=> 22:10:33
```
## 文字列でに日時を返す
### str_datetime
```ruby
sntp.str_datetime  #=>20220102221033
```
## 日時の配列を返す
### datetime
```ruby
sntp.datetime  #=>[2022, 1, 2, 22, 10, 33]
```

## 年 (4 桁)
### sntp.year

## 年 (2 桁)
### sntp.year2

## 月
### sntp.mon

## 日
### sntp.mday

## 曜日
### sntp.wday

## 時
### sntp.hour

## 分
### sntp\.min

## 秒
### sntp.sec

例
```ruby
puts sprintf("%04d-%02d-%02d %02d:%02d:%02d", time.year, time.mon, time.mday, time.hour, time.min, time.sec)
```
