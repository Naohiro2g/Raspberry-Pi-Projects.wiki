```
APTアップデート
sudo apt-get update; sudo apt-get upgrade -y

pipモジュールのバージョンチェック
pip3 show gpiozero
pip3 freeze | grep gpiozero

最近インストールしたもの
sudo pip3 install rpi_ws281x

pip3 install pygame
pip3 install gpiozero

sudo apt-get install ffmpeg
pip3 install ffmpeg matplotlib

node-REDが怪しい。ので、アップデート。
update-nodejs-and-nodered


pygobjectが更新できない！
sudo apt install libglib2.0-dev libgirepository1.0-dev libcairo2-dev -y 


pip自体をアップデート
sudo pip3 install -U pip
pipでインストールされたモジュールをリスト
pip3 list
outdated＝更新可能なものをリスト
pip3 list -o
すべてアップデートしてしまえ！！
sudo pip3 list -o | tail -n +3 | awk '{print $1}' | xargs sudo pip3 install -U --ignore-installed

No space left on deviceエラーが出た時。tmpを一時的に設定。してもダメなときはダメ。
mkdir $HOME/tmp
export TMPDIR=$HOME/tmp
sudo pip3 list -o | tail -n +3 | awk '{print $1}' | xargs sudo pip3 install -U --ignore-installed --no-cache-dir

thonny-pi最新1.5とthonny最新3.2.0が互換性無いので、戻す。
sudo pip3 install thonny==3.1.0 thonny-pi==1.1
sudo pip3 list -o
Package   Version Latest Type 
--------- ------- ------ -----
thonny    3.1.0   3.2.0  wheel
thonny-pi 1.1     1.5    wheel
戻したけど、binの置き場所が変わっちゃったので、desktopファイルを更新。sudo必要。
sudo nano /usr/share/applications/Thonny.desktop
旧
Exec=/usr/bin/thonny %F
新
Exec=/usr/local/bin/thonny %F




依存関係チェック
sudo pip3 check


matplotlibのフォント追加など
import matplotlib

matplotlib.font_manager.findSystemFonts()
matplotlib.font_manager._rebuild()

fm.findSystemFonts()
fm._rebuild()

```


### ジェスチャーセンサーAPDS-9960 I2C
I2C接続で動いたが、ジェスチャーの認識がいまいち。

https://github.com/Naohiro2g/python-apds9960/tree/master/rpi

### VL53L1X Laser Ranging Sensor レーザー測距センサー I2C
I2C接続したが、アドレス現れず。壊れている？

https://github.com/Naohiro2g/vl53l1x-python

### 8x8 dot matrix LED SPI
https://github.com/Naohiro2g/luma.led_matrix/blob/master/doc/install.rst

luma.led_matrix [MAX7219]で動いた。