## はじめに

SNTP クラスのメソッドについては，[[Class_SNTP]] を参照されたい．


# SNTP

WLAN クラスでネットワーク接続することが前提

## Constructor
### sntp = SNTP.new( ) 

コンストラクタの中で，SNTP サーバへの接続と時刻取得の両方を行う．

例
```ruby
sntp = SNTP.new( mode ) 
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
