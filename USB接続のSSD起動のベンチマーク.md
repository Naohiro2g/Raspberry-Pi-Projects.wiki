## ベンチマーク結果 Raspberry Pi 3B
芳しくない。。

https://www.fabshop.jp/【-続報-⑤-】raspberry-pi-3-model-bのssd起動は爆速だった！ベンチマ/

3+のベンチマーク、59.9MB/s

https://www.fabshop.jp/【-続報-番外編-part2-】なしのraspberry-pi-3でもssdから起動して/

ここでは、3Bのベンチマークが57.2MB/sとなっており、3B+とあまり変わらない速さ。
USB2.0の理論的最大転送速度60MB/s ( 480Mbps )に近い。

ところが、Zheino M.2 2280 128GBをEluteng USB3.0ケースに入れたものだと。。

Operations performed:  6000 Read, 4000 Write, 12800 Other = 22800 Total
Read 93.75Mb  Written 62.5Mb  Total transferred 156.25Mb  (21.49Mb/sec)
 1375.33 Requests/sec executed

21.5MB/sと40％以下。内蔵マイクロSDカードよりはかなり速いが。100倍ぐらい？


## ベンチマーク計測法：

###ディスク、パーティションの状態を知る

```
sudo parted -l

Model: CHN NGFF SA2280 128 (scsi)
Disk /dev/sda: 128GB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags:

Number  Start   End     Size    Type     File system  Flags
 1      4194kB  47.7MB  43.5MB  primary  fat16        lba
 2      48.2MB  128GB   128GB   primary  ext4
```


###テストに使うファイル作成（16MB x 128 で、計2GB）

```
sysbench --test=fileio prepare
```
クロックを最大値に固定するユーティリティを起動
（vcgencmd measure_clock arm でチェック。）

```
sudo /etc/init.d/cpufrequtils restart
```

ベンチマーク！

```
sysbench --test=fileio --file-test-mode=rndrw run
```

テスト用データを消す

```
sysbench --test=fileio cleanup
```

ケーブルを変えてみたが、速度変わらず。ケースも変えてみたいのだが。
SSDが悪いのではないのではないか。とすると、インターフェース（ケース）？

### バッファローの外付けSSDで試してみた

```
$ sudo parted -l
Model: BUFFALO SSD-PLU3 (scsi)
Disk /dev/sda: 480GB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags:

Number  Start   End     Size    Type     File system  Flags
 1      4194kB  47.7MB  43.5MB  primary  fat16        lba
 2      48.2MB  480GB   480GB   primary  ext4
```

(17.386Mb/sec) もっと遅かった。。うーむ。