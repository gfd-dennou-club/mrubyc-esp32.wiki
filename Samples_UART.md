## はじめに

UART クラスのメソッドについては，[[Class_UART]] を参照されたい．

## UART の基礎

UART は非同期のシリアル通信である. 非同期のためにクロック用のラインは存在しない.

+ 2 本の信号線で構成される (全二重通信)
  + TX: データ出力
  + RX: データ入力
+ クロック同期式と比べて伝送速度は低速 (最大 20 kbps)
+ UART にはクロック信号がないため, 通信をする前に送受信するデバイス間で通信速度 (ボーレート) を決める必要がある.

![image](https://user-images.githubusercontent.com/32918854/167820329-ec4ed1fe-a1ae-4413-b614-961bb18b1bcb.png)

## GPS

GPS GYSFDMAXB：https://akizukidenshi.com/catalog/g/gM-09990/

GPS の使い方の詳細は以下を参照のこと
+ [[GPSのデータフォーマット|Samples_UART_GPS_format]]を参照のこと．
+ [[GPSのプログラミング (step by step)|Samples_UART_GPS_programming]]を参照のこと．

## サンプル (1)
```ruby
puts "*********************"
puts " UART check (GPS)    "
puts "*********************"

###
### 初期化
###

# GPSの電源を入れる (高専ボードの場合に必要)
gps_pw = GPIO.new(5, GPIO::OUT)
gps_pw.write(0)

# GPS初期化 txPin = 17, rxPin = 16 のため uart_num = 2 とする
gps = UART.new(2, baudrate:9600)

# 出力をデフォルトに戻す
sleep 1  #設定変更の前に多少の時間を置く
gps.puts("$PMTK314,-1*04\r\n")

# 入力データをclear_tx_buffer で消去する
puts "> gps.clear_tx_buffer"
gps.clear_tx_buffer

###
### 到着したデータを読み込んで表示
###
puts "------ Loop Start -----"
loop do
  # バッファに溜まったデータを取得
  puts gps.read( gps.bytes_available )

  # 改行コード(CR+LF)で分割して配列化する場合
  # array = gps.read( gps.bytes_available ).split("\x0D\x0A")

  # 入力データがバッファに溜まるのを待つ
  sleep 1
end
```

以下の様な出力になる
```
*********************
 UART check (GPS)
*********************
> gps.clear_tx_buffer
------ Loop Start -----

$PMTK001,314,3*36
$PMTK010,002*2D
$GPGGA,235942.800,,,,,0,0,,,M,,M,,*4B
$GPGLL,,,,,235942.800,V,N*79
$GPGSA,A,1,,,,,,,,,,,,,,,*1E
$GPGSV,1,1,00*79
$GPRMC,235942.800,V,,,,,0.00,0.00,050180,,,N*42
$GPVTG,0.00,T,,M,0.00,N,0.00,K,N*32
$GPZDA,235942.800,05,01,3880,,*52
$GPGGA,235943.800,,,,,0,0,,,M,,M,,*4A
$GPGLL,,,,,235943.800,V,N*78
$GPGSA,A,1,,,,,,,,,,,,,,,*1E
$GPGSV,1,1,00*79
$GPRMC,235943.800,V,,,,,0.00,0.00,050180,,,N*43
```


## サンプル (1)
```ruby
puts "*********************"
puts " UART check (GPS)    "
puts "*********************"

###
### 初期化
###

# GPSの電源を入れる (高専ボードの場合に必要)
gps_pw = GPIO.new(5, GPIO::OUT)
gps_pw.write(0)

# GPS初期化 txPin = 17, rxPin = 16 のため uart_num = 2 とする
gps = UART.new(2, baudrate:9600)

# 出力を RMS のみに
sleep 1  # 初期化してから少し時間置かないとコマンド受け付けない
gps.puts("$PMTK314,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0*29\r\n")

## 出力をデフォルトに戻すときは以下をコメントアウトすること．
## sleep 1
## gps.puts("$PMTK314,-1*04\r\n")

###
### read メソッドと gets メソッド
###

# データの到着まで少し待つ
sleep 4

# read メソッドでバッファに溜まったデータを取り出す．
puts "> gps.read"
p gps.read( gps.bytes_available )

# データの到着まで少し待つ
sleep 4

# gets メソッドで 1 行分のデータを受け取る
puts "> gps.gets"
p gps.gets

# 残りのデータを read メソッドで表示
puts "> gps.read (remaining)"
p gps.read( gps.bytes_available )

# 入力データをclear_tx_buffer で消去する
puts "> gps.clear_tx_buffer"
gps.clear_tx_buffer

# データ消去直後なので，何もバッファに残っていないので，表示されない
puts "> gps.read"
p gps.read( gps.bytes_available )

###
### 到着したデータを 1 行ずつ読み込んで表示
###

puts "------ Loop Start -----"
loop do
  # 入力データがバッファに溜まるのを待つ
  sleep 3

  # データ取得・表示
  num = 0
  while (num < 13)  # データに欠けがないことを保証
    line  = gps.gets
    num   = line.split(',').size
  end
  p line
  items = line.split(',')
  p items[1]                                     #配列要素の表示
  p "#{items[1][0]}#{items[1][1]}#{items[1][2]}" #最初の3文字分だけ表示

  # 入力データをclear_tx_bufferで消去する
  gps.clear_tx_buffer

  # 待ち時間 (合計で約10秒待つ)
  sleep 7
end
```

