Mojangアカウントを持っていれば、Minecraft Java Edition 1.16.5までをラズパイ4で動かすことができる。おそらく、1.17.1も可能。
Scratch3やPythonでリモコンすることもできる。（1.17以降への対応はハードルあり。）


現在、新しくMinecraftアカウントを作ると、マイクロソフトアカウントと紐付いたものになり、従来のMojangアカウントは作れなくなった。Launcherは、まだ両方に対応しているが、そのうちこれもMicrosoftアカウントのみになるだろう。旧来のユーザーも移行しないかぎりマイクラを起動できなくなるということ。

Minecraft Java Edition 1.16.5まではjava8、1.17からはjava16である。
まいんくらふと.みっくすじゅーす「Minecraftが1.17よりJava 16に最低要件が変更されゲームが起動できない可能性」
https://minecraft.mixjuice.info/2021/06/01/minecraft1-17-java-16/

rpiMikeの方法で、1.16.5まではラズパイ4にインストールして動かすことができている。
「How to setup any version of Minecraft on Pi4」
 - https://www.raspberrypi.org/forums/viewtopic.php?f=78&t=284448
ただし、ここでインストールできるlauncherは、Mojangアカウントのみ対応の古いバージョン。

Microsoftアカウントしかない場合に使えるlauncher、との触れ込みだが、そもそもRaspberry Pi OSで動かない。AMD64バージョンしか存在しない。
 - https://www.minecraft.net/en-us/download/alternative
 - https://snapcraft.io/install/minecraft-launcher-ot/raspbian#install
 - https://www.raspberrypi.org/forums/viewtopic.php?t=301655
 - https://www.raspberrypi.org/forums/viewtopic.php?f=78&t=301655#p1810161