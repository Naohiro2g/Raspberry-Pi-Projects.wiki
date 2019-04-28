```
$ node -v
v8.11.1
```

nodeはあるけど、npmがなかったので、インストール。

```
$ sudo apt-get install npm
```

70個もパッケージがインストールされた。
```
npm -v
1.4.21
```
バージョンがやたら古かったので、アップデート。

```
sudo npm install npm -g
```
よくわからないけど、2回実行したら、インストール完了。

```
$ sudo npm install npm -g
/usr/bin/npx -> /usr/lib/node_modules/npm/bin/npx-cli.js
/usr/bin/npm -> /usr/lib/node_modules/npm/bin/npm-cli.js
+ npm@6.9.0
added 426 packages from 800 contributors in 125.085s

$ npm -v
6.9.0
```

と、ここで、node-redのアップグレードを思い立つ。0.19.4 -> 0.20.5 に。

「Node-RED User Group Japan  -  Raspberry Piで実行する」に従う。
https://nodered.jp/docs/hardware/raspberrypi

このone-lineで。

```
bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)
```

Node v8.11.1  -->  v10.15.3に。
あれ？　npm も　6.9.0  --> 6.4.1に。

というわけで、ps4-wakerを。

```
$ sudo npm install -g ps4-waker
/usr/bin/ps4-waker -> /usr/lib/node_modules/ps4-waker/dist/cli.js
+ ps4-waker@1.8.4
added 9 packages from 12 contributors in 20.484s
```

sudo ps4-wakerで起動。

Second Screen Appを仲介役として接続する。