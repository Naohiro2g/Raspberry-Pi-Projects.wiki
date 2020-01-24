### ジェスチャーセンサーAPDS-9960 I2C
I2C接続で動いたが、ジェスチャーの認識がいまいち。

https://github.com/Naohiro2g/python-apds9960/tree/master/rpi

### VL53L1X Laser Ranging Sensor レーザー測距センサー I2C
I2C接続したが、アドレス現れず。壊れている？

https://github.com/Naohiro2g/vl53l1x-python

### 8x8 dot matrix LED SPI
https://github.com/Naohiro2g/luma.led_matrix/blob/master/doc/install.rst

luma.led_matrix [MAX7219]で動いた。


### ラズパイでメニューバーが消えてしまったとき

cp /etc/xdg/lxpanel/LXDE-pi/panels/panel /home/pi/.config/lxpanel/LXDE-pi/panels/panel
