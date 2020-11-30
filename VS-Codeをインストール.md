https://code.headmelted.com

https://twitter.com/headmelted


この方法で以前は行けたが、何故か失敗。。 1.14がインストールされてしまった。

```
sudo wget -qO - https://packagecloud.io/headmelted/codebuilds/gpgkey | sudo apt-key add -;

sudo nano /etc/apt/sources.list
# Add the line below
deb https://packagecloud.io/headmelted/codebuilds/raspbian/ jessie main

sudo apt-get update 
sudo apt-get install code-oss

code-oss (1.14.0-1497031796) installed 

```


これで行けた。sources.list編集なし。最新バージョン1.42.0がインストールされた。
Raspi-4B Busterでもインストール成功。動作が軽い。

```
sudo wget -qO - https://packagecloud.io/headmelted/codebuilds/gpgkey | sudo apt-key add -;
sudo su
. <( wget -O - https://code.headmelted.com/installers/apt.sh )
exit

```




