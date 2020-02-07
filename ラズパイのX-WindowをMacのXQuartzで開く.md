残念ながら、日本語入力は簡単にはできない。日本語表示、コピペでの入力は可能。

### MacにXQuartzをインストール
brew cask install xquartz

### XQuartzを起動
Application/Utilitiesに入っているXQuartzをダブルクリック
あるいは、
open -a XQuartz 

### ラズパイに接続
New Terminal (command-N)
ssh -X hostname.local

（ForwardX11 yes 書いてないけど、動いてるな。。）


### X Windowアプリを起動

scratch &
mathematica &
leafpad &

