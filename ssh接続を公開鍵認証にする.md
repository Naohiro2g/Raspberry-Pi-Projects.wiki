## パスワード認証によるローカル〜リモート間SSH接続が出来ている前提

さらに、リモートホスト名をhostname001とし、名前解決によりhostname001.localでアクセスできる前提。

## ローカルで鍵ペアを作成する。

```ssh-keygen -t rsa```

~/.ssh/に作成される。
秘密鍵：id_rsa
公開鍵：id_rsa.pub

## リモートに公開鍵を転送／登録　ssh-copy-idコマンド便利！

```ssh-copy-id pi@hostname001.local```

（存在しない場合、）.sshディレクトリとその中にauthorized_keysファイルが作成され、公開鍵id_rsa.pubが中に収容される。

同じ鍵を送ろうとすると、すでにありますと言って何もしない。別の鍵を送ると追記してくれる。素晴らしい。

この時点から鍵による接続が開始される。

## リモートでパスワード認証を廃止したり、ルートログインを禁止したり、する？

```
sudo nano /etc/ssh/sshd_config

PasswordAuthentication no


PermitRootLogin no
PubkeyAuthentication yes

```



## エイリアスで接続できるようにする

```
nano .ssh/config

CheckHostIP no

User pi
Port 22
IdentityFile ~/.ssh/id_rsa

Host itrobot*
    HostName %h.local

Host primbell*
    HostName %h.local

Host nao2g-server
    HostName %h.local
```