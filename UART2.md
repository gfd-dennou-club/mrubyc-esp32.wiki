== UART2 で入出力

```shell
$ idf.py menuconfig

   mrubyc-esp32 
      UART Number for SPIFFS (UART2)

   Component config → ESP-STDIO
      Channel for console output (Custom UART)
      (17) UART TX on GPIO<num>
      (16) UART RX on GPIO<num>     
```

こうすることで，flash は UART0 で行わねばならないが，spiffs は UART2 で行うことができる．
ログ出力は UART2 に表示される．