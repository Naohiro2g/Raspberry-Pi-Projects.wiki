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

