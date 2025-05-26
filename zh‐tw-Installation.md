# 安裝
EN [English](Installation) | TW [繁體中文](zh-tw-Installation) 
## 系統需求
在開始安裝前，請確定你的系統符合以下需求：
- 作業系統： macOS, Linux 或 Windows (包含 WSL).
- [Node.js 18](https://nodejs.org/) 或更新版本
- Git bash

## 複製專案庫
請確保你位於一個空的資料夾中，然後透過以下指令複製 Git 專案：
``` bash
git clone https://github.com/dscs-club/dsoj.git
cd dsoj
```

## 安裝相依套件
``` bash
npm install
```

## 設定環境變數
請依照 `.env.example` 的格式編輯 `.env` 檔案，填入與 `judge0`、`session`、`mongodb`、`JWT` 有關的必要環境變數：
``` bash
## 環境 ##
NODE_ENV=development
HOST_URL=localhost:3000
PORT=3000

## 資料庫金鑰 ##
DB_PASSWD=
DB_HOST=
DB_USER=

## Session 金鑰 ##
JWT_KEY=
SESSION_MAX_AGE=2592000 # 30 天
SESSION_UPDATE_AGE=86400 # 1 天
NEXTAUTH_URL=

# 設為 0 則會顯示 Coming Soon 的內容
COMMING_SOON=0

## judge0 ##
JUDGE0_HOST=http://127.0.0.1:2358
JUDGE0_CALLBACK_URL=http://127.0.0.1:3000/api/judge0/callback
```

## 啟動開發伺服器
在安裝完相依套件並設定好環境變數後，執行下列指令啟動伺服器：
``` bash
npm run dev
```
