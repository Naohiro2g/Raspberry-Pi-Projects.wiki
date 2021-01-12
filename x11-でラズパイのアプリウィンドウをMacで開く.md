ラズパイでのリモート開発で。
ラズパイのアプリウィンドウをMacで開きたい。

MacOS用の X Window System、XQuartzをインストール。
https://www.xquartz.org

XQuartzのターミナルからssh -Xで接続。あるいは、iterm.appなどでssh -Xで接続すれば、XQuartzが起動する。

ラズパイ側のアプリを起動すると、Mac側でアプリウィンドウが開く。
Scratchもいける。VNC接続よりは快適かな？
この状態で、ラズパイ側でアプリウィンドウを開きたいときは、```DISPLAY=:0.0 python3 demo.py```などとする。

Pygame 1.9.6は、この要領でX Window転送できるが、Pygame2はできなくなった？
https://github.com/pygame/pygame/issues/2446
