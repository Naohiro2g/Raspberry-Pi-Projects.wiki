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

authmethod=login
usetls=yes
usestarttls=yes
fromlineoverride=no
```

## メール送信テスト

```
$mail メールアドレス(xxxx@gmail.com など)

Cc:  [enter]
Subject: test [enter]
(本文）hello, test, test

[control] +[d]で終了、送信
```

## 受信メールのヘッダー

```
Return-Path: <naohiro2g@gmail.com>
Received: from nao2g-server ([2405:6585:91e0:900:ab43:c457:63bb:9fc])
        by smtp.gmail.com with ESMTPSA id z15sm10833101pgc.25.2019.03.07.10.07.07
        (version=TLS1 cipher=AES128-SHA bits=128/128);
        Thu, 07 Mar 2019 10:07:09 -0800 (PST)
Message-ID: <5c815dcd.1c69fb81.e9949.6e66@mx.google.com>
From: naohiro2g@gmail.com
X-Google-Original-From: pi@nao2g-server
Received: by nao2g-server (sSMTP sendmail emulation); Fri, 08 Mar 2019 03:07:05 +0900
Date: Fri, 08 Mar 2019 03:07:05 +0900
To: <nao2g@mac.com>
Cc: <naohiro2g@code2create.club>
Subject: test from nao2g-server
X-Mailer: mail (GNU Mailutils 3.1.1)
```