# Setup

本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介
### Weblate
Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。
Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/
目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github
GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。

### 翻譯平台建構
本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。
AWS EC2：t4g.medium
OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
Docker Engine - Community: 20.10.21
Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載
本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。
git clone https://github.com/WeblateOrg/docker-compose
cd docker-compose

### Weblate 設定檔
調整以下設定檔至合適的資訊：docker-compose.override.yml
version: '3'
services:
  weblate:
    ports:
      - 8080:8080
      - 4443:4443
    environment:
      WEBLATE_ADMIN_EMAIL: "ru8tp6@steps.com.tw"WEBLATE_ADMIN_PASSWORD: "<PASSWORD>"
      WEBLATE_SERVER_EMAIL: "ru8tp6@steps.com.tw"
      WEBLATE_DEFAULT_FROM_EMAIL: "ru8tp6@steps.com.tw"
      WEBLATE_EMAIL_HOST: "smtp.gmail.com"
      WEBLATE_EMAIL_PORT: "465"
      WEBLATE_EMAIL_HOST_USER: "ru8tp6@steps.com.tw"
      WEBLATE_EMAIL_HOST_PASSWORD: "<PASSWORD>"
      WEBLATE_SITE_DOMAIN: "weblate.steps.tw"
      WEBLATE_TIME_ZONE: "Asia/Taipei"
  database:
    volumes:
      - ./mnt/postgres-data:/var/lib/postgresql/data
  cache:
    volumes:
      - ./mnt/redis-data:/data

### Weblate 啟動
設定檔完成後可以在 weblate 資料夾建立與啟動。
docker-compose -p weblate -f docker-compose.yml -f docker-compose.override.yml
第一次執行需要等待些許時間初始化。

### 建立翻譯專案檔
專案名稱:FreeOTP
專案網站:https://freeotp.github.io/

## 取出翻譯字串與建立翻譯組件
原始專案中已有多語系架構，因此可延用其架構在 Weblate 翻譯平台上建立翻譯元件與新增正體中文的翻譯語言。
來源
## FreeOTP.ios
* 來源:https://github.com/moda-l10n/freeotp-ios
* 分支(branch):i18n
* 提交(commit):d3a9aac40b019871f5dfb9dc0deb14ef164fd49e
* 版本:3.1.4
* 日期:2023/11/2

## Weblate 翻譯元件
* 組件名稱:ios
* 檔案格式:gettext PO 檔
* 檔案遮罩:locale/*.po
* 單語言的基底語言檔:無
* 語言篩選:^(zh_TW)$

## FreeOTP.android
* 來源:https://github.com/moda-l10n/freeotp-android
* 分支(branch):i18n
* 提交(commit):65f020beee2778f4755d7f711107cb95374c6fbd
* 版本:2.0.3
* 日期:2024/8/15

## Weblate 翻譯元件
* 組件名稱:android
* 檔案格式:Android 字串資源
* 檔案遮罩:mobile/src/main/res/values-*/strings.xml
* 單語言的基底語言檔:mobile/src/main/res/values/strings.xml
* 語言篩選:^(zh-rTW)$





