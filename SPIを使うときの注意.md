SPIを有効にする方法は、raspi-configで良い。/boot/config.txtのdtparam=spi=onが有効になる。

```
確認
$ lsmod | grep -i spi
spidev                 20480  0
spi_bcm2835            20480  0

$ ls -l /dev/spi*
crw-rw---- 1 root spi 153, 0  8月  1 11:05 /dev/spidev0.0
crw-rw---- 1 root spi 153, 1  8月  1 11:05 /dev/spidev0.1
```

/boot/config.txtにSPIを使用するデバイス（LCDとか）などのoverlayがあると、DeviceNotFoundError('SPI device not found')となり、上記確認方法でもデバイスがないと言われる。spidevモジュールもロードされていない。
```'/dev/spi*' にアクセスできません: そのようなファイルやディレクトリはありません```

