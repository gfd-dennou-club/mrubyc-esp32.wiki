```
display = M5LCD.new

# 全画面を赤で塗りつぶす
display.rect(color: [255, 0, 0])

# x, y, 幅、高さを指定
display.rect(
  x: 10,
  y: 20,
  width: 100,
  height: 50,
  color: [0, 0, 0],
  fill: false
)

display.string(
  "Matz.ba.Gany ROBO",
  x: 0,
  y: 90,
  pointsize: 10,
  color: [0, 0, 0]
)

display.line(
  x1: 10,
  y1: 46,
  x2: 23,
  y2: 107,
  color: [255, 255, 255]
)

display.circle(
  x: 70,
  y: 76,
  radius: 10,
  color: [0, 0, 255]
)
```