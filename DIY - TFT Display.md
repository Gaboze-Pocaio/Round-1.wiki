<img src="images/logo.png" width="50%">

## Variations

There are 2 variations of the screen placement.

* Pins on right side of the board (OshPark and Beta)
* Pins on left side of the board (Official Production)

These are only physical rotations of the TFT placement, no other electro mechanical differences exist

<img src="images/screens/screen-locations.jpg" height="350px">

Depending on the board you have, the only impact will are
* config.txt
* /etc/modprobe.d/fbtft.conf

### config.txt
> adjust accordingly
```shell
# PWM audio
dtoverlay=pwm,pin=18,func=2

# Rotate screen for Gameboy Pocket Zero
# 2 = TFT LCD on right, 0 = TFT LCD on left
lcd_rotate=2
```

### fbtft.conf
*TFT LCD footprint on right **(rotate=270)***
```shell
options fbtft_device custom name=fb_ili9341 gpios=reset:25,dc:24 speed=60000000 fps=60 bgr=1 rotate=270 custom=1
```

*TFT LCD footprint on left **(rotate=90)***
```shell
options fbtft_device custom name=fb_ili9341 gpios=reset:25,dc:24 speed=60000000 fps=60 bgr=1 rotate=90 custom=1
```

## Mounting the LCD
|  | LEFT | RIGHT |
| ---- | ---- | ---- |
| PCB | <img src="images/screens/screen-left.jpg" height="250px"> | <img src="images/screens/screen-right.jpg" height="250px"> |
| Alignment | <img src="images/screens/screen-left-alignment.jpg" height="250px"> | <img src="images/screens/screen-right-alignment.jpg" height="250px"> |
| Fold | <img src="images/screens/screen-left-fold.jpg" height="250px"> | <img src="images/screens/screen-right-close.jpg" height="250px"> |

