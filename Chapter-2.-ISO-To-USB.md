
Welcome to the wiki !

![usb](https://github.com/xuan103/alpine_install/blob/master/usb.png)

* * *
## 目錄

*   [介紹](#alpine)
    *   [概述](#overview)

*   [方法](#method)
    *   [下載 Alpine](#download)

*   [準備 Alpine](#ready)

    *   [Windowns](#Windowns)
        *   [1-1. rufus](#rufus)

    *   [Ubuntu](#Ubuntu)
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

    * 操作系統為 Ubuntu 18.04.4,x86 (64 bit)

    * 使用 VMware Workstation 做燒錄媒介

    * 隨身碟：KODAK USB 2.0 K122 32 GB <br />

      ( USB 型號僅供參考，可依據現有的 USB 使用。)

<h1 id="method">方法</h1> 

<h2 id="download">下載 Alpine</h2>

於 “Download” 下載符合安裝硬體設備，此下載 “STANDARD” 的 “x86_64”，如下圖。

* Alpine 官網 : https://alpinelinux.org/downloads/

![download](https://github.com/xuan103/alpine_install/blob/master/download.png)

<br />

<h1 id="ready">準備 Alpine</h2> 

<h2 id="Windowns">Windowns</h3>

<h3 id="rufus">rufus</h3>

- 網頁搜尋 `rufus`

![rufus-1](https://github.com/xuan103/alpine_install/blob/master/rufus-1.png)

- 網頁下滑找到  `Download`

![rufus-2](https://github.com/xuan103/alpine_install/blob/master/rufus-2.png)

-  打開 `rufus` ，插入隨身碟並在 `選擇` 點擊要燒錄 ISO 後下方 `執行` 開始燒錄至隨身碟。

（ `裝置` 右方下拉選擇要燒錄的隨身碟！若電腦上有其他儲存裝置須注意！！）

![rufus-3](https://github.com/xuan103/alpine_install/blob/master/rufus-3.png)

- 提示是否將隨身碟上資料清空。

![rufus-4](https://github.com/xuan103/alpine_install/blob/master/rufus-4.png)

- 完成燒錄。（若要繼續燒錄至其他隨身碟，隨身碟退出後，在 `裝置` 處會自動讀取電腦上可讀取所有儲存裝置！）

![rufus-5](https://github.com/xuan103/alpine_install/blob/master/rufus-5.png)

<h2 id="Ubuntu">Ubuntu</h3>

<h3 id="root">1-1. 登入帳號</h3>

* Alpine 開機後，預設的登入帳號為 `root` ，而且沒有密碼。

![login](https://github.com/xuan103/alpine_install/blob/master/1-1-login.png)

輸入： `root` <br />

<h3 id="eth0">1-2. 設定網路卡</h3>

* 使用 Alpine 預設命令來安裝系統。

![eth0](https://github.com/xuan103/alpine_install/blob/master/4-2-eth0.png)

輸入： `setup-interfaces` <br />
輸入： `ifup eth0` <br />

* `ifup` 指開啟網路卡。<br />
* 安裝過程使用問答方式，若回答想要反悔，只能透過 `Ctrl + C` 重來。
* 若問答看到 `[abc]` ，`abc` 則代表預設的答案。<br />

<h3 id="setup">1-3. 設置安裝套件</h3>

![setup-1](https://github.com/xuan103/alpine_install/blob/master/4-3-1-setup.png)

![setup-2](https://github.com/xuan103/alpine_install/blob/master/4-3-2-setup.png)

輸入1： `setup-apkrepos` 

輸入2： `1` 

(此圖未更新以上方文字為主！)

<h3 id="add">1-4. 安裝必要條件</h3>

![add](https://github.com/xuan103/alpine_install/blob/master/4-4-add.png)

輸入： `apk add util-linux parted syslinux` <br />

<h3 id="lsblk">1-5. 檢查 USB 磁碟區</h3>

![lsblk](https://github.com/xuan103/alpine_install/blob/master/4-5-lsblk.png)

輸入： `lsblk -l` <br />

* 虛擬機隨身碟讀取方式：<br />
  `virtual machine -> removable devices -> usb name -> connect`

<h3 id="burn">1-6. 燒錄至 USB</h3>

![burn](https://github.com/xuan103/alpine_install/blob/master/4-6-burn.png)

輸入1： `parted /dev/sdx mklabel msdos` <br />

輸入2： `yes` <br />

輸入3： `parted /dev/sdb mkpart primary fat32 0% 100%` <br />

輸入4： `mkfs -t vfat /dev/sdb1` <br />

輸入5： `setup-bootable /media/cdrom/ /dev/sdb1` <br />

* `/dev/sdx` 依據 `lsblk -l` 查看隨身碟為哪個

* 虛擬機隨身碟退出方式：<br />
  `virtual machine -> removable devices -> usb name -> disconnect`


<h2 id="references">參考文件</h2>

- 

- 

- 
