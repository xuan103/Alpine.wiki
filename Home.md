# Alpine Linux

Welcome to the Alpine_Linux wiki!

![logo](https://github.com/xuan103/alpine_install/blob/master/alpine.png)

* * *
## 目錄

*   [介紹](#alpine)
    *   [概述](#overview)

*   [方法及步驟](#method)
    *   [下載 Alpine](#download)
        *   [1. 登入帳號](#login)
        *   [2. 安裝系統](#setup)
        *   [3. 設定鍵盤](#keyboard)
        *   [4. 設定電腦名稱](#localhost)
        *   [5. 設定網路卡](#network)
        *   [6. 設定 root 密碼](#passwd)
        *   [7. 設定時區](#time)
        *   [8. 設定 proxy 與 ntp](#proxy)
        *   [9. 設定 alpine repository 與 ssh server ](#url)
        *   [10. 安裝 alpine 到硬碟中](#disk)
        *   [11. 重新開機](#reboot)

    *   [安裝 Alpine](#install)
        *   [1. 登入帳號](#login)
        *   [2. 安裝系統](#setup)
        *   [3. 設定鍵盤](#keyboard)
        *   [4. 設定電腦名稱](#localhost)
        *   [5. 設定網路卡](#network)
        *   [6. 設定 root 密碼](#passwd)
        *   [7. 設定時區](#time)
        *   [8. 設定 proxy 與 ntp](#proxy)
        *   [9. 設定 alpine repository 與 ssh server ](#url)
        *   [10. 安裝 alpine 到硬碟中](#disk)
        *   [11. 重新開機](#reboot)

    *   [使用 Alpine](#use)

*   [參考文件](#references)

* * *

<h1 id="alpine">介紹</h1>

<h2 id="overview">概述</h2>

Alpine Linux 是基於 musl libc 和 busybox 的面向安全的輕量級Linux發行版。


<h1 id="method">方法及步驟</h1>

<h2 id="download">下載 Alpine</h2>

下載 Alpine，本篇文章將使用虛擬機安裝 Alpine，經過測試 STANDARD、VIRTUAL 兩種 Alpine 都可以安裝在虛擬機，所以這邊以 STANDARD 為例。

* Alpine 官網 : https://alpinelinux.org/downloads/

![download](https://github.com/xuan103/alpine_install/blob/master/download.png)

<h2 id="install">安裝 Alpine</h2>

<h3 id="login">1. 登入帳號</h3>

* Alpine 開機後，預設的登入帳號為 `root` ，並且沒有密碼。

![login](https://github.com/xuan103/alpine_install/blob/master/1-1-login.png)

<h3 id="setup">2. 安裝系統</h3>

* 使用 Alpine 預設命令來安裝系統。

![setup](https://github.com/xuan103/alpine_install/blob/master/1-2-setup.png)

* 安裝過程使用問答方式，若回答想要反悔，只能透過 `Ctrl + C` 重來。
* 若問答看到 `[abc]` ，`abc` 則代表預設的答案。

<h3 id="keyboard">3. 設定鍵盤</h3>

![keyboard](https://github.com/xuan103/alpine_install/blob/master/1-3-keyboard.png)

<h3 id="localhost">4. 設定電腦名稱</h3>

![localhost](https://github.com/xuan103/alpine_install/blob/master/1-4-localhost.png)

<h3 id="network">5. 設定網路卡</h3>

![network](https://github.com/xuan103/alpine_install/blob/master/1-5-network.png)

<h3 id="passwd">6. 設定 root 密碼</h3>

![passwd](https://github.com/xuan103/alpine_install/blob/master/1-6-passwd.png)

<h3 id="time">7. 設定時區</h3>

![time](https://github.com/xuan103/alpine_install/blob/master/1-7-time.png)

<h3 id="proxy">8. 設定 proxy 與 ntp </h3>

![proxy](https://github.com/xuan103/alpine_install/blob/master/1-8-proxy.png)

<h3 id="url">9. 設定 `alpine repository` 與 `ssh server`</h3>

* 注意，若網路沒有通， repository 會找不到

![url](https://github.com/xuan103/alpine_install/blob/master/1-9-url.png)

<h3 id="disk">10. 安裝 `alpine` 到硬碟中</h3>

![disk](https://github.com/xuan103/alpine_install/blob/master/1-a-disk.png)

<h3 id="reboot">11. 重新開機</h3>

輸入`reboot`

![reboot](https://github.com/xuan103/alpine_install/blob/master/1-b-reboot.png)
   
<h2 id="use">使用 Alpine</h2>

<h3 id="reboot">11. 重新開機</h3>
1.使用 root 帳號，並用剛才設定的密碼登入

![reboot](https://github.com/xuan103/alpine_install/blob/master/2-1-use-login.png)

2.建立額外帳號，主要是讓 alpine 可以透過 ssh 連入。
* 因為安全性問題，root 帳號不宜開啟 ssh。

![reboot](https://github.com/xuan103/alpine_install/blob/master/2-2-adduser.png)

3.測試網路

![reboot](https://github.com/xuan103/alpine_install/blob/master/2-3-ipaddr.png)

4.開啟 ssh。

![reboot](https://github.com/xuan103/alpine_install/blob/master/2-4-ssh.png)

5.安裝 nano

![reboot](https://github.com/xuan103/alpine_install/blob/master/2-5-nano.png)

6.設定固定 ip

![reboot](https://github.com/xuan103/alpine_install/blob/master/2-6-dhcp.png)

7.設定 dns server

![dns](https://github.com/xuan103/alpine_install/blob/master/2-7-dns.png)



<h2 id="references">參考文件</h2>

- https://wiki.alpinelinux.org/wiki/Alpine_setup_scripts
