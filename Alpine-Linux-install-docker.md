# Alpine Linux install docker

Welcome to the Alpine_Linux install docker wiki!

![docker](https://github.com/xuan103/alpine_install/blob/master/docker.png)

* * *
## 目錄

*   [介紹](#docker)
    *   [概述](#overview)

*   [方法](#method)
    *   [下載 Alpine](#download)
    *   [安裝 docker](#install)
        *   [1-1. 登入帳號](#login)
        *   [1-2. 安裝系統](#setup)
        *   [1-3. 設定鍵盤](#keyboard)
        *   [1-4. 設定電腦名稱](#localhost)
        *   [1-5. 設定網路卡](#network)
        *   [1-6. 設定 root 密碼](#passwd)
        *   [1-7. 設定時區](#time)
        *   [1-8. 設定 proxy 與 ntp](#proxy)
        *   [1-9. 設定 alpine repository 與 ssh server ](#url)
        *   [1-a. 安裝 alpine 到硬碟中](#disk)
        *   [1-b. 重新開機](#reboot)

    *   [使用 docker](#use)
        *   [2-1. 使用 root 帳號](#uselogin)
        *   [2-2. 建立使用著帳號](#adduser)
        *   [2-3. 測試網路](#ipaddr)
        *   [2-4. 嘗試遠端連線稱](#ssh)
        *   [2-5. 安裝 nano](#nano)
        *   [2-6. 設定固定 ip](#dhcp)
        *   [2-7. 設定 dns server](#dns)

*   [參考文件](#references)

* * *

<h1 id="docker">介紹</h1> 

<h2 id="overview">概述</h2> 

Docker 是開放原始碼專案，將應用程式自動化部署為可攜式且可自足的容器，在雲端或內部部署上執行。 Docker 也是一家升級及發展這項技術的公司，並且與雲端、Linux 和 Windows 廠商 (包括 Microsoft) 合作。<br /> <br />


<h1 id="method">方法</h1> 

<h2 id="download">下載 Alpine</h2>

* 以下將使用虛擬機安裝 docker。<br /> <br />

* Alpine 官網 : https://alpinelinux.org/downloads/

![download](https://github.com/xuan103/alpine_install/blob/master/download.png)

<br />

















<h2 id="references">參考文件</h2>

- https://docs.microsoft.com/zh-tw/dotnet/architecture/containerized-lifecycle/what-is-docker