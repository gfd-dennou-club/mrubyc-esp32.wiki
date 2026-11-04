# M5LCD クラス

`M5LCD` は、M5Stackシリーズのディスプレイに図形や文字列を描画するためのクラスです。

内部では M5Unified および M5GFX を使用しています。

AtomS3Rの画面サイズは次のとおりです。

```text
128 x 128 pixels
```

## 基本的な使い方

```ruby
spi = SPI.new
display = M5LCD.new(spi)

display.clear(
  color: [255, 255, 255]
)

display.text(
  "Hello!",
  pos: [10, 10],
  pointsize: 16,
  color: [0, 0, 0]
)
```

---

## API一覧

| メソッド | 説明 |
|---|---|
| `M5LCD.new` | ディスプレイを初期化する |
| `width` | 画面幅を取得する |
| `height` | 画面高さを取得する |
| `clear` | 画面全体を指定色で塗りつぶす |
| `pixel` | 1ピクセルを描画する |
| `rect` | 矩形を描画する |
| `circle` | 円を描画する |
| `line` | 線を描画する |
| `text` | 文字列を描画する |

---

# 初期化

## `M5LCD.new`

ディスプレイを初期化して、`M5LCD` オブジェクトを生成します。spi オブジェクトを引数にとります．

```ruby
display = M5LCD.new(spi)
```

### 戻り値

| 型 | 説明 |
|---|---|
| `M5LCD` | 生成されたディスプレイオブジェクト |

---

# 画面情報

## `width`

現在の画面幅をピクセル単位で返します。

```ruby
screen_width = display.width
```

AtomS3Rでは通常、次の値を返します。

```text
128
```

### 戻り値

| 型 | 説明 |
|---|---|
| `Integer` | 画面幅 |

---

## `height`

現在の画面高さをピクセル単位で返します。

```ruby
screen_height = display.height
```

AtomS3Rでは通常、次の値を返します。

```text
128
```

### 戻り値

| 型 | 説明 |
|---|---|
| `Integer` | 画面高さ |

---

## 画面サイズの確認例

```ruby
spi = SPI.new
display = M5LCD.new(spi)

puts "width:  #{display.width}"
puts "height: #{display.height}"
```

実行結果の例です。

```text
width:  128
height: 128
```

---

# 色の指定

色は、RGB形式の配列で指定します。

```ruby
color: [red, green, blue]
```

各要素には、`0` から `255` の整数を指定します。

| 色 | 指定方法 |
|---|---|
| 黒 | `[0, 0, 0]` |
| 白 | `[255, 255, 255]` |
| 赤 | `[255, 0, 0]` |
| 緑 | `[0, 255, 0]` |
| 青 | `[0, 0, 255]` |
| 黄 | `[255, 255, 0]` |
| 水色 | `[0, 255, 255]` |
| 紫 | `[255, 0, 255]` |
| 灰色 | `[128, 128, 128]` |

例として、赤は次のように指定します。

```ruby
color: [255, 0, 0]
```

---

# 画面の消去

## `clear`

画面全体を指定した色で塗りつぶします。

```ruby
display.clear(
  color: [red, green, blue]
)
```

### キーワード引数

| キーワード | 型 | 必須 | 既定値 | 説明 |
|---|---|---:|---|---|
| `color` | `Array<Integer>` | 省略可 | `[0, 0, 0]` | 画面を塗りつぶす色 |

### 黒で画面を消去

```ruby
display.clear
```

### 白で画面を消去

```ruby
display.clear(
  color: [255, 255, 255]
)
```

### 赤で画面を塗りつぶす

```ruby
display.clear(
  color: [255, 0, 0]
)
```

---

# ピクセルの描画

## `pixel`

指定した座標に1ピクセルを描画します。

```ruby
display.pixel(
  pos: [x, y],
  color: [red, green, blue]
)
```

### キーワード引数

| キーワード | 型 | 必須 | 既定値 | 説明 |
|---|---|---:|---|---|
| `pos` | `Array<Integer>` | 必須 | なし | 描画位置 `[x, y]` |
| `color` | `Array<Integer>` | 省略可 | `[255, 255, 255]` | ピクセルの色 |

### 戻り値

| 戻り値 | 説明 |
|---|---|
| `true` | 描画に成功した |
| `false` | 引数または座標が不正だった |

### 使用例

```ruby
display.pixel(
  pos: [64, 64],
  color: [255, 0, 0]
)
```

### AtomS3Rで有効な座標

```text
x: 0 から 127
y: 0 から 127
```

画面外の座標を指定した場合は、描画せずに `false` を返します。

---

# 矩形の描画

## `rect`

矩形を描画します。

```ruby
display.rect(
  pos: [x, y],
  size: [width, height],
  color: [red, green, blue],
  fill: true
)
```

`pos` は矩形の左上座標です。

### キーワード引数

| キーワード | 型 | 必須 | 既定値 | 説明 |
|---|---|---:|---|---|
| `pos` | `Array<Integer>` | 省略可 | `[0, 0]` | 矩形の左上座標 |
| `size` | `Array<Integer>` | 省略可 | 画面サイズ | `[幅, 高さ]` |
| `color` | `Array<Integer>` | 省略可 | `[255, 255, 255]` | 描画色 |
| `fill` | `true` または `false` | 省略可 | `true` | 塗りつぶしの有無 |

### 戻り値

| 戻り値 | 説明 |
|---|---|
| `true` | 描画に成功した |
| `false` | 引数またはサイズが不正だった |

### 塗りつぶした矩形

`fill` を省略した場合は塗りつぶします。

```ruby
display.rect(
  pos: [10, 20],
  size: [100, 50],
  color: [0, 0, 255]
)
```

次のように明示することもできます。

```ruby
display.rect(
  pos: [10, 20],
  size: [100, 50],
  color: [0, 0, 255],
  fill: true
)
```

### 枠線だけの矩形

```ruby
display.rect(
  pos: [10, 20],
  size: [100, 50],
  color: [0, 0, 255],
  fill: false
)
```

### 画面全体を矩形として塗りつぶす

`pos` と `size` を省略すると、画面全体を対象とします。

```ruby
display.rect(
  color: [255, 0, 0]
)
```

画面全体を塗りつぶすだけの場合は、通常は `clear` の使用を推奨します。

```ruby
display.clear(
  color: [255, 0, 0]
)
```

---

# 円の描画

## `circle`

指定した中心座標と半径で円を描画します。

```ruby
display.circle(
  pos: [center_x, center_y],
  radius: radius,
  color: [red, green, blue],
  fill: true
)
```

`pos` は円の中心座標です。

### キーワード引数

| キーワード | 型 | 必須 | 既定値 | 説明 |
|---|---|---:|---|---|
| `pos` | `Array<Integer>` | 必須 | なし | 円の中心座標 |
| `radius` | `Integer` | 必須 | なし | 円の半径 |
| `color` | `Array<Integer>` | 省略可 | `[255, 255, 255]` | 描画色 |
| `fill` | `true` または `false` | 省略可 | `true` | 塗りつぶしの有無 |

`radius` には1以上の整数を指定します。

### 戻り値

| 戻り値 | 説明 |
|---|---|
| `true` | 描画に成功した |
| `false` | 引数または半径が不正だった |

### 塗りつぶした円

```ruby
display.circle(
  pos: [64, 64],
  radius: 20,
  color: [0, 0, 255]
)
```

### 円周だけを描画

```ruby
display.circle(
  pos: [64, 64],
  radius: 20,
  color: [0, 0, 255],
  fill: false
)
```

---

# 線の描画

## `line`

始点から終点まで線を描画します。

```ruby
display.line(
  pos_start: [x1, y1],
  pos_end: [x2, y2],
  width: line_width,
  color: [red, green, blue]
)
```

### キーワード引数

| キーワード | 型 | 必須 | 既定値 | 説明 |
|---|---|---:|---|---|
| `pos_start` | `Array<Integer>` | 必須 | なし | 線の始点 |
| `pos_end` | `Array<Integer>` | 必須 | なし | 線の終点 |
| `width` | `Integer` | 省略可 | `1` | 線幅 |
| `color` | `Array<Integer>` | 省略可 | `[255, 255, 255]` | 線の色 |

`width` には1以上の整数を指定します。

### 戻り値

| 戻り値 | 説明 |
|---|---|
| `true` | 描画に成功した |
| `false` | 引数または線幅が不正だった |

### 1ピクセル幅の線

```ruby
display.line(
  pos_start: [10, 20],
  pos_end: [110, 20],
  color: [255, 255, 255]
)
```

### 太い線

```ruby
display.line(
  pos_start: [10, 40],
  pos_end: [110, 80],
  width: 4,
  color: [255, 0, 0]
)
```

### 水平線

```ruby
display.line(
  pos_start: [10, 64],
  pos_end: [118, 64],
  width: 2,
  color: [0, 0, 255]
)
```

### 垂直線

```ruby
display.line(
  pos_start: [64, 10],
  pos_end: [64, 118],
  width: 2,
  color: [0, 255, 0]
)
```

---

# 文字列の描画

## `text`

指定した位置に文字列を描画します。

```ruby
display.text(
  "文字列",
  pos: [x, y],
  pointsize: size,
  color: [red, green, blue],
  background: [red, green, blue]
)
```

第1引数に表示する文字列を指定します。

`pos` は文字列を描画する左上座標です。

### 引数

| 引数 | 型 | 必須 | 説明 |
|---|---|---:|---|
| 第1引数 | `String` | 必須 | 表示する文字列 |

### キーワード引数

| キーワード | 型 | 必須 | 既定値 | 説明 |
|---|---|---:|---|---|
| `pos` | `Array<Integer>` | 省略可 | `[0, 0]` | 文字列の左上座標 |
| `pointsize` | `Integer` | 省略可 | `8` | おおよその文字サイズ |
| `color` | `Array<Integer>` | 省略可 | `[255, 255, 255]` | 文字色 |
| `background` | `Array<Integer>` | 省略可 | 透明 | 文字の背景色 |

### 戻り値

| 戻り値 | 説明 |
|---|---|
| `true` | 描画に成功した |
| `false` | 文字列または引数が不正だった |

### 通常の文字列

```ruby
display.text(
  "Hello",
  pos: [10, 20],
  pointsize: 16,
  color: [255, 255, 255]
)
```

### 背景色付きの文字列

```ruby
display.text(
  "READY",
  pos: [40, 100],
  pointsize: 8,
  color: [255, 255, 255],
  background: [0, 100, 0]
)
```

### 既定値で表示

```ruby
display.text("Hello")
```

これは、おおむね次の指定と同じです。

```ruby
display.text(
  "Hello",
  pos: [0, 0],
  pointsize: 8,
  color: [255, 255, 255]
)
```

> `pointsize` は、一般的な印刷用フォントのポイント数ではありません。M5GFXの標準フォントを基準とした、おおよその文字高さとして扱います。

---

# AtomS3R用サンプルプログラム

次のプログラムでは、`M5LCD` クラスのすべてのメソッドを使用します。

```ruby
# M5LCD sample for AtomS3R
# Display size: 128 x 128

spi = SPI.new
display = M5LCD.new(spi)

# 画面サイズの取得
screen_width  = display.width
screen_height = display.height

puts "Display size: #{screen_width} x #{screen_height}"

# 背景
display.clear(
  color: [230, 240, 255]
)

# 画面の外枠
display.rect(
  pos: [0, 0],
  size: [screen_width, screen_height],
  color: [0, 60, 120],
  fill: false
)

# タイトルの背景
display.rect(
  pos: [2, 2],
  size: [124, 20],
  color: [0, 80, 160],
  fill: true
)

# タイトル
display.text(
  "Matz.ba.Gany ROBO",
  pos: [7, 8],
  pointsize: 8,
  color: [255, 255, 255]
)

# 区切り線
display.line(
  pos_start: [4, 26],
  pos_end: [123, 26],
  width: 2,
  color: [0, 80, 160]
)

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

# 小さな円
display.circle(
  pos: [105, 52],
  radius: 10,
  color: [50, 190, 80],
  fill: true
)

# 太さの異なる線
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

# 1ピクセルの描画
display.pixel(
  pos: [8, 103],
  color: [255, 0, 0]
)

display.pixel(
  pos: [9, 102],
  color: [255, 0, 0]
)

display.pixel(
  pos: [9, 103],
  color: [255, 0, 0]
)

display.pixel(
  pos: [9, 104],
  color: [255, 0, 0]
)

display.pixel(
  pos: [10, 103],
  color: [255, 0, 0]
)

# 画面サイズを表示
display.text(
  "#{screen_width}x#{screen_height}",
  pos: [18, 100],
  pointsize: 8,
  color: [0, 0, 0]
)

# 背景色付き文字列
display.text(
  "READY",
  pos: [80, 100],
  pointsize: 8,
  color: [255, 255, 255],
  background: [0, 140, 60]
)

# 画面下部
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

---

# API早見表

| メソッド | 引数またはキーワード | 戻り値 |
|---|---|---|
| `M5LCD.new` | spi, 'rotation' | `M5LCD` |
| `width` | なし | `Integer` |
| `height` | なし | `Integer` |
| `clear` | `color:` | `nil` |
| `pixel` | `pos:`, `color:` | `true` / `false` |
| `rect` | `pos:`, `size:`, `color:`, `fill:` | `true` / `false` |
| `circle` | `pos:`, `radius:`, `color:`, `fill:` | `true` / `false` |
| `line` | `pos_start:`, `pos_end:`, `width:`, `color:` | `true` / `false` |
| `text` | 文字列、`pos:`, `pointsize:`, `color:`, `background:` | `true` / `false` |

---

# 座標について

AtomS3Rの画面サイズは128×128ピクセルです。

左上が原点です。

```text
(0, 0) --------------------> X
  |
  |
  |
  |
  v
  Y
```

有効な座標範囲は次のとおりです。

```text
X座標: 0 から 127
Y座標: 0 から 127
```

`rect` の `pos` は矩形の左上座標です。

```ruby
display.rect(
  pos: [10, 20],
  size: [50, 30],
  color: [255, 0, 0]
)
```

`circle` の `pos` は円の中心座標です。

```ruby
display.circle(
  pos: [64, 64],
  radius: 20,
  color: [0, 0, 255]
)
```

`text` の `pos` は文字列の左上座標です。

```ruby
display.text(
  "Hello",
  pos: [10, 20],
  color: [255, 255, 255]
)
```

`line` では、始点と終点をそれぞれ指定します。

```ruby
display.line(
  pos_start: [10, 10],
  pos_end: [100, 100],
  color: [255, 255, 255]
)
```