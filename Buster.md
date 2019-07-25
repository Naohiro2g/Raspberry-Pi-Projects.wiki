3B+ 起動時に止まる。

3B+/SSD起動/Busterで起動時に問題発生。マウスをつないでいると起きない。つなぐと進む。

起動中にrandom: crng init done で止まっていて、進まないパターン。
SSH、VNCサービス開始まで行ってないので、HDMI出力でしか確認できない。

乱数発生用のエントロピーが不足している。 ？？？
マウスをつなぐと先にすすめる。無線マウスのドングルでも可。
結局、act/pwr LEDやHDMI関連の設定は無関係。Eluteng SATA I/Fでの不具合も無関係だったのかも。

```
メッセージの確認
sudo dmesg | less




haveged効き目なし。Stretchの時、効き目があった人もいるようだ。https://github.com/raspberrypi/linux/issues/2799
sudo apt install haveged
sudo systemctl enable haveged

```