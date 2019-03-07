## Googleの「アプリパスワード」を取得する
「Googleアカウント ヘルプ　ー アプリ パスワードでログイン」
https://support.google.com/accounts/answer/185833?hl=ja

16文字のパスワードが発行されるので、クリップボードにコピー

## ssmtp、mailutilsのインストール

```
$sudo apt-get install ssmtp
$sudo apt-get install mailutils
```

## ssmtp設定

```
$sudo nano /etc/ssmtp/ssmtp.conf

root=ユーザー名（xxxx@gmail.com など)
mailhub=smtp.gmail.com:587
AuthUser=ユーザー名（xxxx@gmail.com など)
AuthPass=パスワ－ド
UseSTARTTLS=YES

## メール送信テスト

```
$mail メールアドレス(xxxx@gmail.com など)

Cc:  [enter]
Subject: test [enter]
(本文）hello, test, test

[control] +[d]で終了、送信
```
