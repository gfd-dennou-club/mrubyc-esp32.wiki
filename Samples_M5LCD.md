```
# AtomS3R M5LCD sample
# Display size: 128 x 128

spi = SPI.new
display = M5LCD.new(spi)  # デフォルトは rotation = 0
#display = M5LCD.new(spi, rotation: 1) # M5stack Basic の場合は rotation = 1 に．

# --------------------------------------------------
# 画面サイズの取得
# --------------------------------------------------

screen_width  = display.width
screen_height = display.height

puts "Display size: #{screen_width} x #{screen_height}"


# --------------------------------------------------
# 画面全体を背景色で消去
# --------------------------------------------------

display.clear(
  color: [230, 240, 255]
)


# --------------------------------------------------
# 外枠を描画
# --------------------------------------------------

display.rect(
  pos: [0, 0],
  size: [screen_width, screen_height],
  color: [0, 60, 120],
  fill: false
)


# --------------------------------------------------
# タイトル部分を塗りつぶす
# --------------------------------------------------

display.rect(
  pos: [2, 2],
  size: [124, 20],
  color: [0, 80, 160],
  fill: true
)

display.text(
  "Matz.ba.Gany ROBO",
  pos: [7, 8],
  pointsize: 8,
  color: [255, 255, 255]
)


# --------------------------------------------------
# 区切り線
# --------------------------------------------------

display.line(
  pos_start: [4, 26],
  pos_end: [123, 26],
  width: 2,
  color: [0, 80, 160]
)


# --------------------------------------------------
# 円の描画
# --------------------------------------------------

# 塗りつぶした円
display.circle(
  pos: [25, 52],
  radius: 16,
  color: [255, 80, 80],
  fill: true
)

# 円周だけの円
display.circle(
  pos: [67, 52],
  radius: 16,
  color: [0, 100, 220],
  fill: false
)

# 小さい塗りつぶし円
display.circle(
  pos: [105, 52],
  radius: 10,
  color: [50, 190, 80],
  fill: true
)


# --------------------------------------------------
# 太さの異なる線
# --------------------------------------------------

display.line(
  pos_start: [8, 77],
  pos_end: [120, 77],
  width: 1,
  color: [0, 0, 0]
)

display.line(
  pos_start: [8, 83],
  pos_end: [120, 83],
  width: 3,
  color: [255, 100, 0]
)

display.line(
  pos_start: [8, 91],
  pos_end: [120, 91],
  width: 5,
  color: [100, 0, 180]
)


# --------------------------------------------------
# 1ピクセル単位の描画
# --------------------------------------------------

# 星のような模様をpixelで描く
display.pixel(pos:[8, 103], color:[255, 0, 0])
display.pixel(pos:[9, 102], color:[255, 0, 0])
display.pixel(pos:[9, 103], color:[255, 0, 0])
display.pixel(pos:[9, 104], color:[255, 0, 0])
display.pixel(pos:[10, 103], color:[255, 0, 0])


# --------------------------------------------------
# 画面サイズを表示
# --------------------------------------------------

display.text(
  "#{screen_width}x#{screen_height}",
  pos: [18, 100],
  pointsize: 8,
  color: [0, 0, 0]
)


# --------------------------------------------------
# 背景色付き文字列
# --------------------------------------------------

display.text(
  "READY",
  pos: [80, 100],
  pointsize: 8,
  color: [255, 255, 255],
  background: [0, 140, 60]
)


# --------------------------------------------------
# 画面下部
# --------------------------------------------------

display.rect(
  pos: [2, 116],
  size: [124, 10],
  color: [0, 40, 80],
  fill: true
)

display.text(
  "mruby/c + M5GFX",
  pos: [13, 117],
  pointsize: 8,
  color: [255, 255, 255]
)
```