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

### サンプル
```ruby
# GPS初期化 txPin = 17, rxPin = 16 のため uart_num = 2 とする
gps = UART.new(2, 9600)

# GPSの電源を設定
gps_pw = GPIO.new(5, GPIO::OUT)
gps_pw.write(0)

# データの到着まで少し待つ
sleep 2

# 4096バイトもデータがないため、nilが表示される
puts "> gps.read(4096)"
p gps.read(4096)

# 4096バイトのデータはないが、
# nonblockのため到着している分のデータが表示される
puts "> gps.read_nonblock(4096)"
puts gps.read_nonblock(4096)

# データの到着まで少し待つ
sleep 2

# 入力データをclear_tx_bufferで消去する
puts "> gps.clear_tx_buffer"
gps.clear_tx_buffer
# こちらは消去されているため何も表示されない
puts "> gps.read_nonblock(4096)"
puts gps.read_nonblock(4096)

puts "*---------------------------*"
# データの到着まで少し待つ
sleep 2

while true
    # 以下、1行ずつ読み込んで表示
    puts gps.gets()
    sleep 1
end
```