## New


# index

* Python初学者向け開発体制の構築
  * [code-oss(VS Code)を使う](../wiki/code-oss-(VS-Code)-を使う)
    * [code-OSS(VS Code)をインストール](../wiki/)
    * [機能拡張を準備](../wiki/)
    * [Python Linter](../wiki/code-oss(VS-Code)のpython-linter設定/)
  * [GitHub.comを使う](../wiki/)
  * [Real-VNCを使う](../wiki/)
  * [VirtualBoxを使う](../wiki/)
  * [SSH接続を使う](../wiki/)
* [アップデート関係](../wiki/update関係)
  * apt-get
  * pip
  * npm
* SSD Boot
  * [OTPを書き換えてUSB起動にする](../wiki/OTPを書き換えてUSB起動にする)
  * [USB接続のSSD起動のベンチマーク](../wiki/USB接続のSSD起動のベンチマーク)
  * [高速化　zRAM設定](../wiki/高速化%E3%80%80zRAM設定%E3%80%80--ChromiumのキャッシュをRAMDISKに)
  * [ChromiumのキャッシュをRAMDISKに](../wiki/高速化%E3%80%80zRAM設定%E3%80%80--ChromiumのキャッシュをRAMDISKに)
* Display
  * OLED display 128 x 64, 128 x 32 in white or blue (https://github.com/Naohiro2g/Adafruit_Python_SSD1306)
    * I2Cでの表示
https://github.com/Naohiro2g/raspioled
    * BME280応用例
https://github.com/Naohiro2g/Adafruit_Python_BME280/blob/master/Adafruit_BME280_Example_OLED.py
  * OLED display 128 x 64, (128 x 32) in white or blue (https://github.com/Naohiro2g/luma.oled)
  * IPS LCD Display 240 x 240 full color (https://github.com/Naohiro2g/Python_ST7789)


### OLED SSD1306 互換品のI2Cアドレスについて

結構いい加減？ 抵抗によるアドレス選択が0x78 or 0x7Aと書かれているが、実際には、0x78の状態で0x76になっている。

0x78 → 0x3C,  0x7A → 0x3Dと、1ビットシフトになっているものもある模様。



### BME280 x OLED SSD1306 x matplotlib in Python
https://github.com/Naohiro2g/Adafruit_Python_BME280/blob/master/BME280_matplotlib.png
https://github.com/Naohiro2g/Adafruit_Python_BME280/blob/master/Adafruit_BME280_Example_OLED_matplotlib.py


## BME-280 Temperature/Humidity/Pressure Sensor via shell script with device tree overlay
Add the line below to /boot/config.sys and reboot.

- dtoverlay=i2c-sensor,bme280,addr=0x76

The command lines to get values:

- cat /sys/bus/i2c/devices/1-0076/iio:device0/in_temp_input
- cat /sys/bus/i2c/devices/1-0076/iio:device0/in_humidityrelative_input
- cat /sys/bus/i2c/devices/1-0076/iio:device0/in_pressure_input

You need to be the 'root' to set values:
- su
- echo 4 > /sys/bus/iio/devices/iio:device0/in_pressure_oversamplig_ratio






# My Raspberry Pi related projects or keyword list

## Python
## Pygame
## Pygame Zero
### PS3 Gamepad
### Mu Editor, Jupyter Notebook
### IDLE
### Thonny
## OpenCV


### RetroPie
## GPIO Zero
### Recipes
### MPC3004/MCP3008 10-bit A/D Converter, SPI
### MPC-6050 3-axis gyroscope, 3-axis accelerometer, I2C
### PCA9685 16-ch 12-bit PWM Controller, I2C
### SG90(compatible) Micro Servo Moter
### DC Motor TB6612FNG 2-ch Motor Driver

### BME280 Environmental Sensor (Temperature Humidity Pressure), i2C / SPI
I2C接続でOLED Display(I2C, SSD1306, 128 x 64)への表示、matplotlibによるリアルタイムグラフ表示ができている。今後、データロギング／表示機能追加。

https://github.com/Naohiro2g/Adafruit_Python_BME280
https://github.com/Naohiro2g/Adafruit_Python_BME280/blob/master/Adafruit_BME280_Example_OLED.py
https://github.com/Naohiro2g/Adafruit_Python_BME280/blob/master/Adafruit_BME280_Example_OLED_matplotlib.py

### Rotary Encoder / with LED
### CdS Cell Light Sensor
### 
## Minecraft
## USB Webcam fswebcam
## Scratch 1.4 / 2.0 / 3.0 / Extension

# Ras-Pi Settings
## USB Boot
## Swap
## zRAM


## Voice
### OpenJTalk
### Julius
### Google AIY Project: Voice Kit

## Sound / Visual, and Instruments
## SonicPi
## OSC - MIDI


## raspi2png Screen shot capture and keybind

### Mathematica
### OMXplayerGUI

### Node-RED


#### Not Raspberry Pi related
##### ESP32
##### ESP-EYE
##### MicroPython
##### Pyboard
##### Arduino