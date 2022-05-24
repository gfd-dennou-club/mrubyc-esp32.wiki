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

### サンプル (1)
```ruby
# GPSの電源を入れる (高専ボードの場合に必要)
gps_pw = GPIO.new(5, GPIO::OUT)
gps_pw.write(0)

# GPS初期化 txPin = 17, rxPin = 16 のため uart_num = 2 とする
gps = UART.new(2, 9600)

# 出力をデフォルトに戻す
gps.write("$PMTK314,-1*04\r\n")

# データの到着まで少し待つ
sleep 2

# read メソッドで 100 バイト分のデータを受け取る
# 指定したバイト数分のデータを受け取れない場合は nill が返る
puts "> gps.read"
p gps.read(100)

# 入力データをclear_tx_bufferで消去する
puts "> gps.clear_tx_buffer"
gps.clear_tx_buffer

# データの到着まで少し待つ
sleep 2

# 4096バイトのデータはないが、
# nonblockのため到着している分のデータが表示される
puts "> gps.read_nonblock(4096)"
puts gps.read_nonblock(4096)

# 入力データをclear_tx_bufferで消去する
puts "> gps.clear_tx_buffer"
gps.clear_tx_buffer

# こちらは消去されているため何も表示されない
puts "> gps.read_nonblock(4096)"
puts gps.read_nonblock(4096)

# 以下、到着したデータを 1 行ずつ読み込んで表示
puts "> gps.gets"
while true
  puts  gps.gets()
  sleep 1
end
```

### サンプル (2)

```ruby
# GPS初期化 txPin = 17, rxPin = 16 のため uart_num = 2 とする
gps = UART.new(2, 9600)

# 出力を RMC に限定する.
#gps.write("$PMTK314,-1*04\r\n")
gps.write("$PMTK314,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0*29\r\n")

while true

  # バッファをクリア
  gps.clear_tx_buffer

  # 3 秒間バッファに溜める
  sleep 3

  # データ取得・表示
  lines = gps.read_nonblock(4096).split('$')
  while true
    line = lines.pop.split(',')
    if line[0] == "GPRMC"
      puts "*** #{line} ***"
      puts "*** STATUS : #{line[2]} ***"
      if line[2] == "A" && line.size == 13
        puts "*** LAT  : #{line[3]} #{line[4]} ***"
        puts "*** LNG  : #{line[5]} #{line[6]} ***"

        year = "20#{line[9][4]}#{line[9][5]}"
        mon  = "#{line[9][2]}#{line[9][3]}"
        day  = "#{line[9][0]}#{line[9][1]}"

        hour = "#{line[1][0]}#{line[1][1]}"
        min  = "#{line[1][2]}#{line[1][3]}"
        sec  = "#{line[1][4]}#{line[1][5]}"
        puts "*** TIME : #{year}-#{mon}-#{day} #{hour}:#{min}:#{sec} UTC ***"
      end
      break
    end
  end

  sleep 8
end
```
