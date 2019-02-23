## USB起動が無効になっていることを確認する

```
vcgencmd otp_dump | grep 17:
17:1020000a  ← 無効（1桁目が1）
```

## config.txtを編集して再起動する

sudo nano /boot/config.txt

最終行に2行書き込む。

```
# Enable USB Boot
program_usb_boot_mode=1
```

再起動で、OTP： One Time Programmableメモリーが書き換わる。

## USB起動が有効になったことを確認する

```
$ vcgencmd otp_dump | grep 17:
17:3020000a  ← 有効（1桁目が3）
```

config.txtを再び編集、設定行をコメントアウトしておく。

```
# Enable USB Boot
#program_usb_boot_mode=1
```

program_usb_boot_timeout=1
を書くと、タイムアウトが2秒から5秒に延長される。HDDだとスピンアップ時間が必要だが、SDDの場合は不要。

逆に、SDカードスロットのタイムアウトが長いので短くする方法。
カーネルのバージョンが一致しているboot領域だけSDカードに入れておくと良いらしい。
https://dbpro.xyz/6177

カーネル更新時が面倒。。