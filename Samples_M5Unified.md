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
=begin
spi = SPI.new(miso_pin:38, mosi_pin:23, sclk_pin:18)     # M5 stack Core2
#spi = SPI.new(miso_pin:19, mosi_pin:23, sclk_pin:18)    # M5 stack Basic
sdspi = SDSPI.new(spi, cs_pin:4, mount_point:'/sdcard')  # M5 stack Basic, Core2


puts "M5Unified initialized"
puts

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
=end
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

screen_width  = m5.lcd_width
screen_height = m5.lcd_height

puts "width:  #{screen_width}"
puts "height: #{screen_height}"
puts


# ------------------------------------------------------------
# 3. clear
# ------------------------------------------------------------

puts "--------------------------------"
puts "3. clear"
puts "--------------------------------"

m5.lcd_clear(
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
m5.lcd_rect(
  pos: [0, 0],
  size: [screen_width, screen_height],
  color: [0, 60, 120],
  fill: false
)

# 塗りつぶし矩形
m5.lcd_rect(
  pos: [10, 10],
  size: [100, 40],
  color: [0, 90, 180],
  fill: true
)

# 枠線のみ
m5.lcd_rect(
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
m5.lcd_line(
  pos_start: [10, 65],
  pos_end: [screen_width - 10, 65],
  width: 1,
  color: [0, 0, 0]
)

# 3ピクセル
m5.lcd_line(
  pos_start: [10, 75],
  pos_end: [screen_width - 10, 75],
  width: 3,
  color: [255, 120, 0]
)

# 5ピクセルの斜線
m5.lcd_line(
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
m5.lcd_circle(
  pos: [45, 155],
  radius: 20,
  color: [255, 80, 80],
  fill: true
)

# 円周
m5.lcd_circle(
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

m5.lcd_pixel(
  pos: [pixel_x, pixel_y],
  color: pixel_color
)

m5.lcd_pixel(
  pos: [pixel_x - 1, pixel_y],
  color: pixel_color
)

m5.lcd_pixel(
  pos: [pixel_x + 1, pixel_y],
  color: pixel_color
)

m5.lcd_pixel(
  pos: [pixel_x, pixel_y - 1],
  color: pixel_color
)

m5.lcd_pixel(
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

m5.lcd_text(
  "M5Unified",
  pos: [15, 185],
  pointsize: 20,
  color: [0, 0, 0]
)

m5.lcd_text(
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
puts "charging:        #{m5.battery_charging?}"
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

  m5.speaker_set_volume( 20 ) # 80% 音量

  m5.speaker_tone(frequency: 523, duration: 1000)   # C5, 150ms
  sleep 0.2

  m5.speaker_note(note: "C", duration: 500, octave: 4)
  sleep 0.2
  m5.speaker_note(note: "D", duration: 500, octave: 4)
  sleep 0.2
  m5.speaker_note(note: "E", duration: 500, octave: 4)
  sleep 0.2
  m5.speaker_note(note: "F", duration: 500, octave: 4)
  sleep 1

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
      if m5.imu_accel_available?
        puts "  ACC:  #{m5.imu_accel_x}, #{m5.imu_accel_y}, #{m5.imu_accel_z}"
      else
        puts "  ACC:  unavailable"
      end

      # ジャイロ
      # 単位は通常 degree/second (度/秒)
      if m5.imu_gyro_available?
        puts "  GYRO: #{m5.imu_gyro_x}, #{m5.imu_gyro_y}, #{m5.imu_gyro_z}"
      else
        puts "  GYRO: unavailable"
      end

      # 地磁気 mx, my, mz
      if m5.imu_magnet_available?
        puts "  MAG:  #{m5.imu_magnet_x}, #{m5.imu_magnet_y}, #{m5.imu_magnet_z}"
      else
        puts "  MAG:  unavailable"
      end

      puts "  TEMP: #{m5.imu_temperature}"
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
  m5.lcd_clear(
    color: [255, 255, 255]
  )

  m5.lcd_text(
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

      m5.lcd_circle(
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
puts "Press the A, B, C, and Power buttons for 10 seconds"

m5.lcd_clear(
  color: [240, 240, 240]
)

m5.lcd_text(
  "Button test",
  pos: [10, 10],
  pointsize: 18,
  color: [0, 0, 0]
)

# 約10秒間テストする
# 500回 × 0.02秒 = 約10秒
500.times do
  # ボタンイベントの状態を更新
  m5.button_read

  # Button A
  if m5.button_a_was_pressed?
    puts "Button A: pressed"

    m5.lcd_text(
      "Button A",
      pos: [10, 50],
      pointsize: 16,
      color: [255, 255, 255],
      background: [0, 100, 200]
    )
  end

  if m5.button_a_was_released?
    puts "Button A: released"
  end

  if m5.button_a_clicked?
    puts "Button A: clicked"
  end

  # Button B
  if m5.button_b_was_pressed?
    puts "Button B: pressed"

    m5.lcd_text(
      "Button B",
      pos: [10, 78],
      pointsize: 16,
      color: [255, 255, 255],
      background: [0, 100, 200]
    )
  end

  if m5.button_b_was_released?
    puts "Button B: released"
  end

  if m5.button_b_clicked?
    puts "Button B: clicked"
  end

  # Button C
  if m5.button_c_was_pressed?
    puts "Button C: pressed"

    m5.lcd_text(
      "Button C",
      pos: [10, 106],
      pointsize: 16,
      color: [255, 255, 255],
      background: [0, 100, 200]
    )
  end

  if m5.button_c_was_released?
    puts "Button C: released"
  end

  if m5.button_c_clicked?
    puts "Button C: clicked"
  end

  # Power button
  if m5.button_power_was_pressed?
    puts "Power button: pressed"

    m5.lcd_text(
      "Power",
      pos: [10, 134],
      pointsize: 16,
      color: [255, 255, 255],
      background: [0, 100, 200]
    )
  end

  if m5.button_power_was_released?
    puts "Power button: released"
  end

  if m5.button_power_clicked?
    puts "Power button: clicked"
  end

  sleep 0.02
end


# ------------------------------------------------------------
# 終了画面
# ------------------------------------------------------------

m5.lcd_clear(
  color: [20, 70, 130]
)

m5.lcd_text(
  "TEST COMPLETE",
  pos: [20, 80],
  pointsize: 24,
  color: [255, 255, 255]
)

m5.lcd_text(
  "See serial log",
  pos: [45, 120],
  pointsize: 16,
  color: [255, 255, 255]
)

puts
puts "================================"
puts " All tests completed"
puts "================================"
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


# --------------------------------------------------
# 画面サイズの取得
# --------------------------------------------------

screen_width  = m5.lcd_width
screen_height = m5.lcd_height

puts "Display size: #{screen_width} x #{screen_height}"


# --------------------------------------------------
# 画面全体を背景色で消去
# --------------------------------------------------

m5.lcd_clear(
  color: [230, 240, 255]
)


# --------------------------------------------------
# 外枠を描画
# --------------------------------------------------

m5.lcd_rect(
  pos: [0, 0],
  size: [screen_width, screen_height],
  color: [0, 60, 120],
  fill: false
)


# --------------------------------------------------
# タイトル部分を塗りつぶす
# --------------------------------------------------

m5.lcd_rect(
  pos: [2, 2],
  size: [124, 20],
  color: [0, 80, 160],
  fill: true
)

m5.lcd_text(
  "Matz.ba.Gany ROBO",
  pos: [7, 8],
  pointsize: 8,
  color: [255, 255, 255]
)


# --------------------------------------------------
# 区切り線
# --------------------------------------------------

m5.lcd_line(
  pos_start: [4, 26],
  pos_end: [123, 26],
  width: 2,
  color: [0, 80, 160]
)


# --------------------------------------------------
# 円の描画
# --------------------------------------------------

# 塗りつぶした円
m5.lcd_circle(
  pos: [25, 52],
  radius: 16,
  color: [255, 80, 80],
  fill: true
)

# 円周だけの円
m5.lcd_circle(
  pos: [67, 52],
  radius: 16,
  color: [0, 100, 220],
  fill: false
)

# 小さい塗りつぶし円
m5.lcd_circle(
  pos: [105, 52],
  radius: 10,
  color: [50, 190, 80],
  fill: true
)


# --------------------------------------------------
# 太さの異なる線
# --------------------------------------------------

m5.lcd_line(
  pos_start: [8, 77],
  pos_end: [120, 77],
  width: 1,
  color: [0, 0, 0]
)

m5.lcd_line(
  pos_start: [8, 83],
  pos_end: [120, 83],
  width: 3,
  color: [255, 100, 0]
)

m5.lcd_line(
  pos_start: [8, 91],
  pos_end: [120, 91],
  width: 5,
  color: [100, 0, 180]
)


# --------------------------------------------------
# 1ピクセル単位の描画
# --------------------------------------------------

# 星のような模様をpixelで描く
m5.lcd_pixel(pos:[8, 103], color:[255, 0, 0])
m5.lcd_pixel(pos:[9, 102], color:[255, 0, 0])
m5.lcd_pixel(pos:[9, 103], color:[255, 0, 0])
m5.lcd_pixel(pos:[9, 104], color:[255, 0, 0])
m5.lcd_pixel(pos:[10, 103], color:[255, 0, 0])


# --------------------------------------------------
# 画面サイズを表示
# --------------------------------------------------

m5.lcd_text(
  "#{screen_width}x#{screen_height}",
  pos: [8, 8],
  pointsize: 8,
  color: [0, 0, 0]
)


# --------------------------------------------------
# 背景色付き文字列
# --------------------------------------------------

m5.lcd_text(
  "READY",
  pos: [80, 100],
  pointsize: 8,
  color: [255, 255, 255],
  background: [0, 140, 60]
)


# --------------------------------------------------
# 画面下部
# --------------------------------------------------

m5.lcd_rect(
  pos: [2, 116],
  size: [124, 10],
  color: [0, 40, 80],
  fill: true
)

m5.lcd_text(
  "mruby/c + M5GFX",
  pos: [13, 117],
  pointsize: 8,
  color: [255, 255, 255]
)


# ------------------------------------------------------------
# 9. バッテリー・電源情報
# ------------------------------------------------------------

puts "--------------------------------"
puts "9. Power and battery"
puts "--------------------------------"

puts "battery level:   #{m5.battery_level} %"
puts "battery voltage: #{m5.battery_voltage} mV"
puts "battery current: #{m5.battery_current} mA"
puts "charging:        #{m5.battery_charging?}"
puts


# ------------------------------------------------------------
# 11. Speaker
# ------------------------------------------------------------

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
      if m5.imu_accel_available?
        puts "  ACC:  #{m5.imu_accel_x}, #{m5.imu_accel_y}, #{m5.imu_accel_z}"
      else
        puts "  ACC:  unavailable"
      end

      # ジャイロ
      # 単位は通常 degree/second (度/秒)
      if m5.imu_gyro_available?
        puts "  GYRO: #{m5.imu_gyro_x}, #{m5.imu_gyro_y}, #{m5.imu_gyro_z}"
      else
        puts "  GYRO: unavailable"
      end

      # 地磁気 mx, my, mz
      if m5.imu_magnet_available?
        puts "  MAG:  #{m5.imu_magnet_x}, #{m5.imu_magnet_y}, #{m5.imu_magnet_z}"
      else
        puts "  MAG:  unavailable"
      end

      puts "  TEMP: #{m5.imu_temperature}"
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
# 14. Button
# ------------------------------------------------------------

puts "--------------------------------"
puts "14. Buttons"
puts "--------------------------------"
puts "Press the A, B, C, and Power buttons for 10 seconds"

m5.lcd_clear(
  color: [240, 240, 240]
)

m5.lcd_text(
  "Button test",
  pos: [10, 10],
  pointsize: 8,
  color: [0, 0, 0]
)

# 約10秒間テストする
# 500回 × 0.02秒 = 約10秒
500.times do
  # ボタンイベントの状態を更新
  m5.button_read

  # Button A
  if m5.button_a_was_pressed?
    puts "Button A: pressed"

    m5.lcd_text(
      "Button A",
      pos: [10, 30],
      pointsize: 8,
      color: [255, 255, 255],
      background: [0, 100, 200]
    )
  end

  if m5.button_a_was_released?
    puts "Button A: released"
  end

  if m5.button_a_clicked?
    puts "Button A: clicked"
  end

  sleep 0.02
end


# ------------------------------------------------------------
# 終了画面
# ------------------------------------------------------------

m5.lcd_clear(
  color: [20, 70, 130]
)

m5.lcd_text(
  "TEST COMPLETE",
  pos: [10, 30],
  pointsize: 8,
  color: [255, 255, 255]
)

puts
puts "================================"
puts " All tests completed"
puts "================================"
```