M5 Stack Basic などで使われる ILI934x のディスプレイ用クラス．

M5 stack Basic などを使う場合は，ディスプレイはこの LCDSPI クラスを使い，I2C センサーには I2C センサーを使うとよい
(M5Unified クラスでも画面表示できるが，その際は外部の I2C センサーが使えなくなる．M5 stack Basic などは，内部と外部の I2C バスが同じなので)．

```
# LCDSPI sample for M5Stack Basic / Gray / Fire

spi = SPI.new(
  miso_pin: 19,
  mosi_pin: 23,
  clk_pin: 18
)

display = LCDSPI.new(
  spi,
  cs_pin: 14,
  dc_pin: 27,
  rst_pin: 33,
  bl_pin: 32,
  rotation: 1
)

puts "LCD: #{display.width}x#{display.height}"

display.clear(color: [235, 242, 250])

display.rect(
  pos: [5, 5],
  size: [display.width-10, display.height-10],
  color: [30, 60, 100],
  fill: false
)

display.rect(
  pos: [8, 8],
  size: [304, 42],
  color: [20, 90, 170]
)

display.text(
  "LCDSPI for mruby/c",
  pos: [18, 18],
  pointsize: 20,
  color: [255, 255, 255]
)

display.line(
  pos_start: [16, 68],
  pos_end: [304, 68],
  width: 3,
  color: [230, 100, 20]
)

display.circle(
  pos: [70, 125],
  radius: 38,
  color: [220, 50, 50],
  fill: false
)

display.circle(
  pos: [160, 125],
  radius: 30,
  color: [40, 170, 90]
)

display.circle(
  pos: [250, 125],
  radius: 38,
  color: [40, 90, 210],
  fill: false
)

# Baseline and descender check: g, j, p, q, y descend below the baseline.
display.text(
  "Hello from Ruby",
  pos: [24, 176],
  pointsize: 24,
  color: [25, 25, 35]
)

display.text(
  "M5Stack_Basic",
  pos: [88, 215],
  pointsize: 16,
  color: [255, 255, 255],
  background: [30, 60, 100]
)

display.pixel(pos: [4, 4], color: [255, 0, 0])

num = 0
loop do
  display.text(
    "#{num % 100}",
    pos: [280, 215],
    pointsize: 16,
    color: [255, 255, 255],
    background: [30, 60, 100]
  )
  num += 1
  sleep 1
end
```