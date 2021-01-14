# 公式版、復活

2020年10月12日、VS Codeのラズパイ用ビルド（ARM32ビット版）が復活。
https://twitter.com/code/status/1315371339012739072?lang=en

https://code.visualstudio.com/#alt-downloads
.debのARM版をダウンロード、ダブルクリックでインストールできる。

# headmelted版は、2021年1月に終了

https://github.com/headmelted/codebuilds/commit/affb4a97411474c94d37e514aba3a9b9e5f27ad3#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5


========================================================================

VS Codeのオープンソース版、Code OSSをラズパイで動かすことができる。

 - https://code.headmelted.com
 - https://twitter.com/headmelted

カタログには1.14が登録されている。これが、32ビット版の最終版。

```
sudo wget -qO - https://packagecloud.io/headmelted/codebuilds/gpgkey | sudo apt-key add -;

sudo nano /etc/apt/sources.list
# Add the line below
deb https://packagecloud.io/headmelted/codebuilds/raspbian/ jessie main

sudo apt-get update 
sudo apt-get install code-oss

code-oss (1.14.0-1497031796) installed 

```


以下の方法で新しいバージョンがインストールできる。
Raspi-4B Busterでもインストール成功。動作が軽い。

```
sudo wget -qO - https://packagecloud.io/headmelted/codebuilds/gpgkey | sudo apt-key add -;
sudo su
. <( wget -O - https://code.headmelted.com/installers/apt.sh )
exit

```

