## M5 stack, Core2 テスト

SD カード，外部 I2C センサーとの共存のチェック．

M5 stack Basic は I2C センサー使えない → 画面は LCDSPI クラスを使う

```
# ============================================================
# M5Unified class test
#
# 想定機種:
#   M5Stack Core2
#   M5Stack CoreS3
#   AtomS3
#   AtomS3R
#
# Button ID:
#   0 = Button A
#   1 = Button B
#   2 = Button C
#   3 = Power Button
# ============================================================

# 現状では，SPI.new は M5Unified.new より先に行わないといけない
spi = SPI.new(miso_pin:38, mosi_pin:23, clk_pin:18)     # M5 stack Core2
#spi = SPI.new(miso_pin:19, mosi_pin:23, clk_pin:18)      # M5 stack Basic
sdspi = SDSPI.new(spi, cs_pin:4, mount_point:'/sdcard')  # M5 stack Basic, Core2

# ------------------------------------------------------------
# 初期化
# ------------------------------------------------------------

puts "================================"
puts " M5Unified class test"
puts "================================"

m5 = M5Unified.new(
  rotation: 1,
  imu: true,
  rtc: true,
  speaker: true,
  microphone: false,
  output_power: true,
  clear_display: true
)

puts "M5Unified initialized"
puts

# 外部センサー
# 
i2c = I2C.new(sda_pin: 32, scl_pin: 33)
dps310 = DPS310.new(i2c, osr: :x16 )
3.times do |i|
  if dps310.read
    puts "Temp: #{dps310.temperature} C"
    puts "Pres: #{dps310.pressure / 100.0} hPa"
  end
  sleep 1
end

puts "-----ファイル出力-----"
f1 = File.open("/sdcard/herohero.txt", "w") #新規作成
f1.puts("Hello mruby/c! \n")
f1.close
f2 = File.open("/sdcard/herohero.txt", "a") #追記
f2.puts("Hi, mruby/c!\n")
f2.close
f3 = File.open("/sdcard/herohero.txt", "a") #追記
f3.puts("Kon-nichiwa, mruby/c!")
f3.close
puts ""

puts "-----ファイル内の全データを一度に取り出す(read)-----"
f4 = File.open("/sdcard/herohero.txt", "r")
puts f4.read
f4.close
puts ""

puts "----- 1 行ずつファイル内のデータを取り出す(gets)-----"
f5 = File.open("/sdcard/herohero.txt", "r")
while (text = f5.gets)
  puts text
end
f5.close
puts ""

puts "------ディレクトリ内の表示-------"
puts Dir.childrenFiles("/sdcard")
puts ""
#puts Dir.childrenDirs("/sdcard")
#puts ""
#puts Dir.children("/sdcard")
#puts ""

puts "------ファイル名の変更と確認-------"
# rename bar.txt to piyo.txt
File.rename("/sdcard/herohero.txt", "/sdcard/hogehero.txt")
puts Dir.childrenFiles("/sdcard")
puts ""

puts "------ファイルの削除と確認-------"
File.delete("/sdcard/hogehero.txt")
puts Dir.childrenFiles("/sdcard")
puts ""

# Clear up.
sdspi.umount()

# ------------------------------------------------------------
# 1. ボード情報
# ------------------------------------------------------------

puts "--------------------------------"
puts "1. Board information"
puts "--------------------------------"

puts "board ID: #{m5.board}"
puts


# ------------------------------------------------------------
# 2. 画面サイズ
# ------------------------------------------------------------

puts "--------------------------------"
puts "2. Display size"
puts "--------------------------------"

screen_width  = m5.width
screen_height = m5.height

puts "width:  #{screen_width}"
puts "height: #{screen_height}"
puts


# ------------------------------------------------------------
# 3. clear
# ------------------------------------------------------------

puts "--------------------------------"
puts "3. clear"
puts "--------------------------------"

m5.clear(
  color: [235, 242, 250]
)

puts "clear: OK"
sleep 0.5


# ------------------------------------------------------------
# 4. rect
# ------------------------------------------------------------

puts "--------------------------------"
puts "4. rect"
puts "--------------------------------"

# 画面外枠
m5.rect(
  pos: [0, 0],
  size: [screen_width, screen_height],
  color: [0, 60, 120],
  fill: false
)

# 塗りつぶし矩形
m5.rect(
  pos: [10, 10],
  size: [100, 40],
  color: [0, 90, 180],
  fill: true
)

# 枠線のみ
m5.rect(
  pos: [120, 10],
  size: [100, 40],
  color: [220, 60, 60],
  fill: false
)

puts "rect: OK"
sleep 0.5


# ------------------------------------------------------------
# 5. line
# ------------------------------------------------------------

puts "--------------------------------"
puts "5. line"
puts "--------------------------------"

# 1ピクセル
m5.line(
  pos_start: [10, 65],
  pos_end: [screen_width - 10, 65],
  width: 1,
  color: [0, 0, 0]
)

# 3ピクセル
m5.line(
  pos_start: [10, 75],
  pos_end: [screen_width - 10, 75],
  width: 3,
  color: [255, 120, 0]
)

# 5ピクセルの斜線
m5.line(
  pos_start: [10, 90],
  pos_end: [screen_width - 10, 130],
  width: 5,
  color: [120, 0, 180]
)

puts "line: OK"
sleep 0.5


# ------------------------------------------------------------
# 6. circle
# ------------------------------------------------------------

puts "--------------------------------"
puts "6. circle"
puts "--------------------------------"

# 塗りつぶし円
m5.circle(
  pos: [45, 155],
  radius: 20,
  color: [255, 80, 80],
  fill: true
)

# 円周
m5.circle(
  pos: [100, 155],
  radius: 20,
  color: [0, 100, 220],
  fill: false
)

puts "circle: OK"
sleep 0.5


# ------------------------------------------------------------
# 7. pixel
# ------------------------------------------------------------

puts "--------------------------------"
puts "7. pixel"
puts "--------------------------------"

# 十字形
pixel_color = [0, 140, 40]
pixel_x = 150
pixel_y = 155

m5.pixel(
  pos: [pixel_x, pixel_y],
  color: pixel_color
)

m5.pixel(
  pos: [pixel_x - 1, pixel_y],
  color: pixel_color
)

m5.pixel(
  pos: [pixel_x + 1, pixel_y],
  color: pixel_color
)

m5.pixel(
  pos: [pixel_x, pixel_y - 1],
  color: pixel_color
)

m5.pixel(
  pos: [pixel_x, pixel_y + 1],
  color: pixel_color
)

puts "pixel: OK"
sleep 0.5


# ------------------------------------------------------------
# 8. text
# ------------------------------------------------------------

puts "--------------------------------"
puts "8. text"
puts "--------------------------------"

m5.text(
  "M5Unified",
  pos: [15, 185],
  pointsize: 20,
  color: [0, 0, 0]
)

m5.text(
  "mruby/c",
  pos: [15, 212],
  pointsize: 16,
  color: [255, 255, 255],
  background: [0, 80, 160]
)

puts "text: OK"
sleep 1.0


# ------------------------------------------------------------
# 9. バッテリー・電源情報
# ------------------------------------------------------------

puts "--------------------------------"
puts "9. Power and battery"
puts "--------------------------------"

puts "battery level:   #{m5.battery_level} %"
puts "battery voltage: #{m5.battery_voltage} mV"
puts "battery current: #{m5.battery_current} mA"
puts "charging:        #{m5.charging?}"
puts


# ------------------------------------------------------------
# 10. RTC
# ------------------------------------------------------------

puts "--------------------------------"
puts "10. RTC"
puts "--------------------------------"

if m5.rtc_available?
  puts "RTC: available"

  m5.rtc_set(
    year: 2026,
    month: 11,
    day: 5,
    hour: 22,
    minute: 30,
    second: 0
  )

  year   = m5.rtc_year
  month  = m5.rtc_month
  day    = m5.rtc_day
  hour   = m5.rtc_hour
  minute = m5.rtc_minute
  second = m5.rtc_second

  puts "date: #{year}/#{month}/#{day}"
  puts "time: #{hour}:#{minute}:#{second}"
else
  puts "RTC: not available"
end

puts


# ------------------------------------------------------------
# 11. Speaker
# ------------------------------------------------------------

puts "--------------------------------"
puts "11. Speaker"
puts "--------------------------------"

if m5.speaker_available?
  puts "Speaker: available"

  m5.speaker_volume = 80

  m5.tone(523, 150)   # C5, 150ms
  sleep 0.2

  m5.tone(659, 150)   # E5, 150ms
  sleep 0.2

  m5.tone(784, 250)   # G5, 250ms
  sleep 0.3

  m5.speaker_stop

  puts "Speaker test: OK"
else
  puts "Speaker: not available"
end

puts


# ------------------------------------------------------------
# 12. IMU
# ------------------------------------------------------------

puts "--------------------------------"
puts "12. IMU"
puts "--------------------------------"

if m5.imu_available?
  puts "IMU: available"

  10.times do |i|
    if m5.imu_read
      puts "sample #{i + 1}"

      # 加速度 accel_x, accel_y, accel_z
      # 単位は通常 g. 1 g は地球の重力加速度 9.8 m/s^2
      if m5.accel_available?
        puts "  ACC:  #{m5.accel_x}, #{m5.accel_y}, #{m5.accel_z}"
      else
        puts "  ACC:  unavailable"
      end

      # ジャイロ
      # 単位は通常 degree/second (度/秒)
      if m5.gyro_available?
        puts "  GYRO: #{m5.gyro_x}, #{m5.gyro_y}, #{m5.gyro_z}"
      else
        puts "  GYRO: unavailable"
      end

      # 地磁気 mx, my, mz
      if m5.magnet_available?
        puts "  MAG:  #{m5.magnet_x}, #{m5.magnet_y}, #{m5.magnet_z}"
      else
        puts "  MAG:  unavailable"
      end

      puts "  TEMP: #{m5.temperature}"
    else
      puts "IMU read failed"
    end

    sleep 0.2
  end
else
  puts "IMU: not available"
end

puts


# ------------------------------------------------------------
# 13. Touch
# ------------------------------------------------------------

puts "--------------------------------"
puts "13. Touch"
puts "--------------------------------"

if m5.touch_available?
  puts "Touch: available"
  puts "Touch the screen for 10 seconds"

  # タッチテスト用画面
  m5.clear(
    color: [255, 255, 255]
  )

  m5.text(
    "Touch test",
    pos: [10, 10],
    pointsize: 18,
    color: [0, 0, 0]
  )

  # 500回 × 0.02秒 = 約10秒
  500.times do
    m5.touch_read

    if m5.touch_pressed?
      puts "pressed: #{m5.touch_x}, #{m5.touch_y}"
    end

    if m5.touching?
      x = m5.touch_x
      y = m5.touch_y

      m5.circle(
        pos: [x, y],
        radius: 3,
        color: [255, 0, 0],
        fill: true
      )
    end

    if m5.touch_released?
      puts "released: #{m5.touch_x}, #{m5.touch_y}"
    end

    if m5.touch_clicked?
      puts "clicked: #{m5.touch_x}, #{m5.touch_y}"
    end

    if m5.touch_holding?
      puts "holding: #{m5.touch_x}, #{m5.touch_y}"
    end

    sleep 0.02
  end
else
  puts "Touch: not available"
end

puts


# ------------------------------------------------------------
# 14. Button
# ------------------------------------------------------------

puts "--------------------------------"
puts "14. Buttons"
puts "--------------------------------"

puts "Press buttons for 10 seconds"
puts "Button IDs: 0=A, 1=B, 2=C, 3=Power"

m5.clear(
  color: [240, 240, 240]
)

m5.text(
  "Button test",
  pos: [10, 10],
  pointsize: 18,
  color: [0, 0, 0]
)

# 500回 × 0.02秒 = 約10秒
500.times do
  # ボタンイベントの状態を更新
  m5.update

  4.times do |button_id|
    if m5.button_was_pressed?(button_id)
      puts "button #{button_id}: pressed"

      m5.text(
        "Button #{button_id}",
        pos: [10, 50 + button_id * 28],
        pointsize: 16,
        color: [255, 255, 255],
        background: [0, 100, 200]
      )
    end

    if m5.button_was_released?(button_id)
      puts "button #{button_id}: released"
    end

    if m5.button_clicked?(button_id)
      puts "button #{button_id}: clicked"
    end

    if m5.button_pressed_for?(button_id, 1000)
      puts "button #{button_id}: held for 1 second"
    end
  end

  sleep 0.02
end


# ------------------------------------------------------------
# 終了画面
# ------------------------------------------------------------

m5.clear(
  color: [20, 70, 130]
)

m5.text(
  "TEST COMPLETE",
  pos: [20, 80],
  pointsize: 24,
  color: [255, 255, 255]
)

m5.text(
  "See serial log",
  pos: [45, 120],
  pointsize: 16,
  color: [255, 255, 255]
)

puts
puts "================================"
puts " All tests completed"
puts "================================"

=begin

# Core2 / CoreS3 / AtomS3 / AtomS3R example

m5 = M5Unified.new(
  rotation: 1,
  imu: true,
  rtc: true,
  speaker: true,
  microphone: false,
  output_power: true,
  clear_display: true
)

m5.clear(color: [245, 245, 245])
m5.text("M5Unified + mruby/c", pos: [8, 8], pointsize: 16, color: [0, 0, 0])


i2c = I2C.new(sda_pin: 32 , scl_pin: 33 )

dps310 = DPS310.new(i2c, osr: :x16 )

2.times do |i|
  if dps310.read
    puts "Temp: #{dps310.temperature} C"
    puts "Pres: #{dps310.pressure / 100.0} hPa"
  end
  sleep 1
end


loop do
  m5.update

  if m5.touch_available?
    m5.touch_read
    if m5.touching?
      m5.circle(pos: [m5.touch_x, m5.touch_y], radius: 3, color: [255, 0, 0])
    end
  end

  if m5.imu_available? && m5.imu_read
    puts "ACC #{m5.accel_x}, #{m5.accel_y}, #{m5.accel_z}"
    puts "GYR #{m5.gyro_x}, #{m5.gyro_y}, #{m5.gyro_z}"
    if m5.mag_available?
      puts "MAG #{m5.magnet_x}, #{m5.magnet_y}, #{m5.magnet_z}"
    end
  end

  # Button IDs: 0=A, 1=B, 2=C, 3=Power
  if m5.button_was_pressed?(0)
    m5.tone(880, 100) if m5.speaker_available?
  end

  sleep 0.5
end
=end
```

## 小型サイズ (ATOM S3R) のディスプレイ確認用

```
# ============================================================
# M5Unified class test
#
# 想定機種:
#   M5Stack Core2
#   M5Stack CoreS3
#   AtomS3
#   AtomS3R
#
# Button ID:
#   0 = Button A
#   1 = Button B
#   2 = Button C
#   3 = Power Button
# ============================================================


# ------------------------------------------------------------
# 初期化
# ------------------------------------------------------------

puts "================================"
puts " M5Unified class test"
puts "================================"

m5 = M5Unified.new(
  rotation: 1,
  imu: true,
  rtc: true,
  speaker: true,
  microphone: false,
  output_power: true,
  clear_display: true
)

puts "M5Unified initialized"
puts

# 外部センサー
# 
i2c = I2C.new(sda_pin: 2, scl_pin: 1)
dps310 = DPS310.new(i2c, osr: :x16 )
3.times do |i|
  if dps310.read
    puts "Temp: #{dps310.temperature} C"
    puts "Pres: #{dps310.pressure / 100.0} hPa"
  end
  sleep 1
end


# --------------------------------------------------
# 画面サイズの取得
# --------------------------------------------------

screen_width  = m5.width
screen_height = m5.height

puts "Display size: #{screen_width} x #{screen_height}"


# --------------------------------------------------
# 画面全体を背景色で消去
# --------------------------------------------------

m5.clear(
  color: [230, 240, 255]
)


# --------------------------------------------------
# 外枠を描画
# --------------------------------------------------

m5.rect(
  pos: [0, 0],
  size: [screen_width, screen_height],
  color: [0, 60, 120],
  fill: false
)


# --------------------------------------------------
# タイトル部分を塗りつぶす
# --------------------------------------------------

m5.rect(
  pos: [2, 2],
  size: [124, 20],
  color: [0, 80, 160],
  fill: true
)

m5.text(
  "Matz.ba.Gany ROBO",
  pos: [7, 8],
  pointsize: 8,
  color: [255, 255, 255]
)


# --------------------------------------------------
# 区切り線
# --------------------------------------------------

m5.line(
  pos_start: [4, 26],
  pos_end: [123, 26],
  width: 2,
  color: [0, 80, 160]
)


# --------------------------------------------------
# 円の描画
# --------------------------------------------------

# 塗りつぶした円
m5.circle(
  pos: [25, 52],
  radius: 16,
  color: [255, 80, 80],
  fill: true
)

# 円周だけの円
m5.circle(
  pos: [67, 52],
  radius: 16,
  color: [0, 100, 220],
  fill: false
)

# 小さい塗りつぶし円
m5.circle(
  pos: [105, 52],
  radius: 10,
  color: [50, 190, 80],
  fill: true
)


# --------------------------------------------------
# 太さの異なる線
# --------------------------------------------------

m5.line(
  pos_start: [8, 77],
  pos_end: [120, 77],
  width: 1,
  color: [0, 0, 0]
)

m5.line(
  pos_start: [8, 83],
  pos_end: [120, 83],
  width: 3,
  color: [255, 100, 0]
)

m5.line(
  pos_start: [8, 91],
  pos_end: [120, 91],
  width: 5,
  color: [100, 0, 180]
)


# --------------------------------------------------
# 1ピクセル単位の描画
# --------------------------------------------------

# 星のような模様をpixelで描く
m5.pixel(pos:[8, 103], color:[255, 0, 0])
m5.pixel(pos:[9, 102], color:[255, 0, 0])
m5.pixel(pos:[9, 103], color:[255, 0, 0])
m5.pixel(pos:[9, 104], color:[255, 0, 0])
m5.pixel(pos:[10, 103], color:[255, 0, 0])


# --------------------------------------------------
# 画面サイズを表示
# --------------------------------------------------

m5.text(
  "#{screen_width}x#{screen_height}",
  pos: [18, 100],
  pointsize: 8,
  color: [0, 0, 0]
)


# --------------------------------------------------
# 背景色付き文字列
# --------------------------------------------------

m5.text(
  "READY",
  pos: [80, 100],
  pointsize: 8,
  color: [255, 255, 255],
  background: [0, 140, 60]
)


# --------------------------------------------------
# 画面下部
# --------------------------------------------------

m5.rect(
  pos: [2, 116],
  size: [124, 10],
  color: [0, 40, 80],
  fill: true
)

m5.text(
  "mruby/c + M5GFX",
  pos: [13, 117],
  pointsize: 8,
  color: [255, 255, 255]
)

``` 


## IMU 校正

### 校正中の動かし方

ジャイロ；静かな机の上へ本体を置き、動かさずに保持します。ジャイロは静止時に各軸が0度毎秒になるよう補正します。

加速度：本体の各面を順番に下へ向け、静止させます。各方向で約2秒保持するのが目安です。M5Unifiedの公式例も、できるだけ多くの面を下にして静止させることを推奨しています。

地磁気：地磁気センサを搭載している場合は、本体をゆっくり多方向へ回転させます。


```
 M5Unified IMU calibration sample
m5 = M5Unified.new(
  rotation: 1,
  imu: true,
  rtc: false,
  speaker: false,
  microphone: false
)

unless m5.imu_available?
  puts "IMU is not available"
  exit
end

puts "IMU calibration starts"
puts "1. Keep the unit still for gyro calibration"
puts "2. Put each face down and hold for about 2 seconds"
puts "3. Slowly rotate in several directions if a magnetometer is present"

# 64 is the strength used by the official M5Unified example.
m5.imu_calibration_start(
  accel: 64,
  gyro: 64,
  mag: 64
)

# About 15 seconds at 100 Hz.
1_500.times do
  m5.imu_calibration_update
  sleep 0.01
end

if m5.imu_calibration_finish(save: true)
  puts "Calibration completed and saved to NVS"
else
  puts "Calibration save failed"
end

# Confirm corrected values.
20.times do
  if m5.imu_read
    puts "ACC #{m5.accel_x}, #{m5.accel_y}, #{m5.accel_z}"
    puts "GYR #{m5.gyro_x}, #{m5.gyro_y}, #{m5.gyro_z}"
    if m5.magnet_available?
      puts "MAG #{m5.magnet_x}, #{m5.magnet_y}, #{m5.magnet_z}"
    end
  end
  sleep 0.1
end
```