
Welcome to the wiki !

![usb](https://github.com/xuan103/alpine_install/blob/master/usb.png)

* * *
## 目錄

*   [介紹](#alpine)
    *   [概述](#overview)

*   [方法](#method)
    *   [下載 Alpine](#download)
    *   [準備 Alpine](#ready)
        *   [1-1. 登入帳號](#root)
        *   [1-2. 設定網路卡](#eth0)
        *   [1-3. 設置安裝套件](#setup)
        *   [1-4. 安裝必要條件](#add)
        *   [1-5. 檢查 USB 磁碟區](#lsblk)
        *   [1-6. 燒錄至 USB](#burn)

*   [參考文件](#references)

* * *

<h1 id="alpine">介紹</h1> 

<h2 id="overview">概述</h2> 

Alpine Linux 是基於 musl libc 和  busybox 及 apk 的輕量級 Linux 發行版。<br />

* 以下範例設備：

    * 操作系統為 Ubuntu 16.04.6,x86 (64 bit)

    * 使用 VMware Workstation做燒錄媒介

    * 隨身碟：KODAK USB 2.0 K122 32 GB <br />

      ( USB 型號僅供參考，可依據現有的 USB 使用。)

<h1 id="method">方法</h1> 

<h2 id="download">下載 Alpine</h2>

於 “Download” 下載符合安裝硬體設備，此下載 “STANDARD” 的 “x86_64”，如下圖。

* Alpine 官網 : https://alpinelinux.org/downloads/

![download](https://github.com/xuan103/alpine_install/blob/master/download.png)

<br />

<h2 id="ready">準備 Alpine</h2> 

<h3 id="root">1-1. 登入帳號</h3>

* Alpine 開機後，預設的登入帳號為 `root` ，而且沒有密碼。

![login](https://github.com/xuan103/alpine_install/blob/master/1-1-login.png)

輸入： `root` <br />

<h3 id="eth0">1-2. 設定網路卡</h3>

* 使用 Alpine 預設命令來安裝系統。

![setup](https://github.com/xuan103/alpine_install/blob/master/1-2-setup.png)

輸入： `setup-alpine` <br />

* 安裝過程使用問答方式，若回答想要反悔，只能透過 `Ctrl + C` 重來。
* 若問答看到 `[abc]` ，`abc` 則代表預設的答案。<br />

<h3 id="setup">1-3. 設置安裝套件</h3>

![keyboard](https://github.com/xuan103/alpine_install/blob/master/1-3-keyboard.png)

輸入1： `tw` <br />

輸入2： `tw` <br />

* `tw` 表示 `taiwan` 。

<h3 id="add">1-4. 安裝必要條件</h3>

![localhost](https://github.com/xuan103/alpine_install/blob/master/1-4-localhost.png)

* 此為範例。

輸入： `test` <br />

<h3 id="lsblk">1-5. 檢查 USB 磁碟區</h3>

![network](https://github.com/xuan103/alpine_install/blob/master/1-5-network.png)

* 使用預設 `enter鍵` * 3 <br />

<h3 id="burn">1-6. 燒錄至 USB</h3>

![passwd](https://github.com/xuan103/alpine_install/blob/master/1-6-passwd.png)

* 此為範例。

輸入1： `root` <br />

輸入2： `root` <br />

<h2 id="references">參考文件</h2>

- 

- 

- 
