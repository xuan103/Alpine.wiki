# Alpine Linux

Welcome to the Alpine_Linux wiki!

![logo](https://github.com/xuan103/alpine_install/blob/master/alpine.png)

* * *
## 目錄

*   [介紹](#alpine)
    *   [概述](#overview)

*   [方法及步驟](#method)
    *   [下載 Alpine](#download)

    *   [安裝 Alpine](#install)

    *   [使用 Alpine](#use)

*   [參考文件](#references)

* * *

<h2 id="alpine">介紹</h2>

<h3 id="overview">概述</h3>

Alpine Linux 是基於 musl libc 和 busybox 的面向安全的輕量級Linux發行版。

<h2 id="method">方法及步驟</h2>

<h3 id="download">下載 Alpine</h3>

下載 Alpine，本篇文章將使用虛擬機安裝 Alpine，經過測試 STANDARD、VIRTUAL 兩種 Alpine 都可以安裝在虛擬機，所以這邊以 STANDARD 為例。

* Alpine 官網 : https://alpinelinux.org/downloads/


<h3 id="install">安裝 Alpine</h3>

1. 登入帳號
* Alpine 開機後，預設的登入帳號為 `root` ，並且沒有密碼。

![login](https://github.com/xuan103/alpine_install/blob/master/01-login.png)

2. 安裝系統
* 使用 Alpine 預設命令來安裝系統。

![setup](https://github.com/xuan103/alpine_install/blob/master/02-setup.png)

* 安裝過程使用問答方式，若回答想要反悔，只能透過 `Ctrl + C` 重來。
* 若問答看到 `[abc]` ，`abc` 則代表預設的答案。

3. 設定鍵盤。

![keyboard](https://github.com/xuan103/alpine_install/blob/master/03-keyboard.png)

4. 設定電腦名稱。

![localhost](https://github.com/xuan103/alpine_install/blob/master/04-localhost.png)

5. 設定網路卡。 

![network](https://github.com/xuan103/alpine_install/blob/master/05-network.png)

6.設定 root 密碼。

![passwd](https://github.com/xuan103/alpine_install/blob/master/06-passwd.png)

7.設定時區。

![time](https://github.com/xuan103/alpine_install/blob/master/07-time.png)

8.設定 proxy 與 ntp 。



9.設定 `alpine repository` 與 `ssh server`。

* 注意，若網路沒有通， repository 會找不到

![url](https://github.com/xuan103/alpine_install/blob/master/09-url.png)

10.安裝 `alpine` 到硬碟中。

![disk](https://github.com/xuan103/alpine_install/blob/master/10-disk.png)

11.重新開機。

輸入`reboot`

![reboot](https://github.com/xuan103/alpine_install/blob/master/11-reboot.png)
   
<h3 id="use">使用 Alpine</h3>

1.使用 root 帳號，並用剛才設定的密碼登入。

![reboot](https://github.com/xuan103/alpine_install/blob/master/01-use-login.png)

2.建立額外帳號，主要是讓 alpine 可以透過 ssh 連入。
* 因為安全性問題，root 帳號不宜開啟 ssh。

![reboot](https://github.com/xuan103/alpine_install/blob/master/03-adduser.png)

3.測試網路。

![reboot](https://github.com/xuan103/alpine_install/blob/master/04-ipaddr.png)

4.開啟 ssh。

![reboot](https://github.com/xuan103/alpine_install/blob/master/05-ssh.png)

5.安裝 nano。

![reboot](https://github.com/xuan103/alpine_install/blob/master/06-nano.png)

6.設定固定 ip。

![reboot](https://github.com/xuan103/alpine_install/blob/master/07-dhcp.png)

7.設定 dns server。

![dns](https://github.com/xuan103/alpine_install/blob/master/08-dns.png)



<h2 id="references">參考文件</h2>

- https://wiki.alpinelinux.org/wiki/Alpine_setup_scripts
