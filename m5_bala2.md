## M5stack BALA2 fire のサンプル 

```
$val = 0

def set_motor(i2c, wheel_left, wheel_right)
  # speed in 0, 1, 2, 3

  data = Array.new
  data[0] = 0x00
  data[1] = [wheel_left, 0x03].min
  data[2] = 0x00
  data[3] = [wheel_right, 0x03].min
  data[4] = 0x00
  i2c.write(0x3a, data)
end

def set_servo(i2c, pos, angle)
  if pos < 1
    pos = 1
  elsif pos > 8
    pos = 8
  end
  pos = pos - 1
  i2c.write( 0x3a, [0x20 | pos, angle * 2 & 0xFF] )
  puts "Servo #{pos + 1} angle set to: #{angle}"
end

i2c = I2C.new()
sen = ADC.new( 36 )

set_servo( i2c, 1, 0 )
sleep 0.1

100.times do
  $val = sen.read_raw
  if $val > 300
#    set_motor( i2c, -3,  0 ) # right course
    set_motor( i2c,  0, -3 ) # left course
  else
#    set_motor( i2c,  0, -3 ) # right course
    set_motor( i2c, -3,  0 ) # left course
  end
  sleep 0.1
end
set_motor( i2c, 0, 0 )
sleep 0.5

set_servo( i2c, 1, 90 )
sleep 1
set_servo( i2c, 1, 0 )
```