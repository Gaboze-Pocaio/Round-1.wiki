<img src="images/logo.png" width="50%">

## Pin Reference
> Attempting to work with an ILI9342 2.6" TFT

| 2.6" TFT  | Adafruit PiTFT Plus 3.5" | RPi Pin  | RPi GPIO  | Gaboze Pocaio Breakout |
| :----  | :----  | ----:  | ----:  | ----: |
| TE | *NC* | *NC* | *NC* | *N/A* |
| \#CS | TFT_CS  | 24  | GPIO8 (SPI_CE0_1) | CS |
| RS  | TFT_DC | 22 | GPIO25 | RS |
| \#WR | SCLK | 23 | GPIO11 (SPI_CLK) | WR |
| \#RD | *NC* | *NC* | *NC* | *N/A* |
| SDI  | MOSI  | 19 | GPIO10 (SPI_MOSI) | RD |
| SDO  | *NC* | *NC* | *NC* | *N/A* |

