The [[Ellduino development board]] includes a set of [Arduino Due](TBD) compatible expansion headers.

 #  | Arduino Pin | SMT32F0 PIN | PWM    | ADC | Serial     | Other 
----|-------------|-------------|--------|-----|------------|-------
  0 | D0 / RX0    | PA10        | T1  C3 |  -  | USART1 RX  | 
  1 | D1 / TX0    | PA9         | T1  C2 |  -  | USART1 TX  |
  2 | D2          | PA8         | T1  C1 |  -  |            |
  3 | D3          | PC9         | T3  C4 |  -  |            |
  4 | D4          | PC8         | T3  C2 |  -  |            |
  5 | D5          | PA7         | T14 C1 |  -  |            |
  6 | D6          | PA3         | T15 C2 |  A3 |            | Comparator in P
  7 | D7          | PA2         | T15 C1 |  A2 |            | Comparator in N
  8 | D8          | PB10        | T2  C3 |  -  |            |
  9 | D9          | PB11        | T2  C4 |  -  |            |
 10 | D10         | PA15        | T2  C1 |  -  | SPI1 NSS   |
 11 | D11         | PB5         | T3  C2 |  -  | SPI1 MOSI  |
 12 | D12         | PB4         | T3  C1 |  -  | SPI1 MISO  |
 13 | D13         | PB3         | T2  C2 |  -  | SPI1 SCK   |
    | GND         | GND         |        |     |            |
    | AREF        | N/C         |        |     |            |
    | SDA1        | PF7         |        |     | I2C2 SDA   |
    | SCL1        | PF6         |        |     | I2C2 SCL   |
----|-------------|-------------|--------|-----|------------|-------
 14 | TX3         | PC6         |        |     | -          |
 15 | RX3         | PC7         |        |     | -          |
 16 | TX2         | PA14        |        |     | USART2 TX  |
 17 | RX2         | PD2         |        |     | -          |
 18 | TX1         | PB6         |        |     | USART1 TX  |
 19 | RX1         | PB7         |        |     | USART1 RX  |
 20 | SDA         | PB9         |        |     | I2C1 SDA   |
 21 | SCL         | PB8         |        |     | I2C1 SCL   |
 
 