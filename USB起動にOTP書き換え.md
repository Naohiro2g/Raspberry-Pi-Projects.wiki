vcgencmd otp_dump | grep 17:
無効
17:1020000a



sudo nano /boot/config.txt

最終行に2行書き込む。
# Enable USB Boot
program_usb_boot_mode=1

再起動で、OTP： One Time Programmableメモリーが書き換わる。

vcgencmd otp_dump | grep 17:
有効
17:3020000a


sudo nano /boot/config.txt
コメントアウトしておく。