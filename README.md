# 世界民謠樂器探險隊

給國小三年級學生使用的世界民謠樂器互動學習網站起始專案。

## 專案內容

```text
world-folk-music-adventure/
├── index.html
├── package.json
├── vercel.json
├── README.md
└── data/
    └── instruments.json
```

- `index.html`：響應式學生端網站介面與互動程式。
- `data/instruments.json`：九個地區的樂器、文化及地理介紹資料。
- `package.json`：專案基本資訊與本機預覽指令。
- `vercel.json`：Vercel 靜態網站部署設定。

## 目前版本的功能與限制

目前提供可部署的前端起始版，包含：
- 班級代碼與學生姓名輸入介面（展示流程）。
- 九個地區的世界民謠樂器探索入口。
- 樂器介紹、文化故事及地理位置。
- 簡易選擇題示範。
- 瀏覽器本機學習進度示範（localStorage）。

**重要：目前尚未連接 Supabase 雲端資料庫。**
因此登入欄位尚未驗證教師建立的班級／學生名單；學習進度只存在目前瀏覽器，不會跨裝置同步；教師管理後台、Excel 匯入、正式成績統計及雲端權限控管也尚未實作。請勿將此展示版當成正式學生個資系統使用。

## 本機預覽

需要安裝 Node.js。於專案資料夾執行：

```bash
npm install
npm run dev
```

也可以使用任何靜態網站伺服器。不要直接以 `file://` 開啟，因為瀏覽器可能阻擋 JSON fetch；請透過本機伺服器預覽。

## 推送到 GitHub

1. 在 GitHub 建立一個新的 repository，例如 `world-folk-music-adventure`。
2. 解壓縮本 ZIP。
3. 將專案資料夾內的所有檔案上傳至 repository 根目錄，確認 `index.html` 位於根目錄。
4. 或在專案資料夾執行：

```bash
git init
git add .
git commit -m "Initial world folk music adventure website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/world-folk-music-adventure.git
git push -u origin main
```

將 `YOUR-USERNAME` 替換成自己的 GitHub 帳號名稱。

## 連接 Vercel

1. 登入 https://vercel.com/ 並使用 GitHub 帳號登入。
2. 選擇 **Add New → Project**。
3. 匯入 `world-folk-music-adventure` repository。
4. Framework Preset 選 **Other**。
5. Build Command 留空；Output Directory 使用 `.`（或依 Vercel 專案設定採用根目錄靜態部署）。
6. 按 **Deploy**。
7. 部署完成後，Vercel 會提供網站網址。之後推送更新到 GitHub，Vercel 可自動重新部署。

## 下一階段：Supabase 雲端功能

正式上線給學生使用前，建議完成：
1. 建立 Supabase 專案。
2. 設計教師、班級、學生、探索進度、答題紀錄及徽章資料表。
3. 設定 Row Level Security（RLS）政策。
4. 建立安全的學生登入識別流程；只有班級代碼與姓名不足以驗證學生身分。
5. 建立教師登入及教師專屬班級權限。
6. 實作 Excel 名單匯入、成績統計及報表匯出。
7. 將前端的本機 `localStorage` 進度改為 Supabase 雲端儲存。

**安全提醒：** Supabase `service_role` 金鑰絕不可放在前端或提交到 GitHub。前端只能使用公開 anon/publishable key，並必須搭配正確的 RLS；需要高權限的匯入或管理工作應由受保護的伺服器端功能執行。

## 教學內容編輯

可直接編輯 `data/instruments.json`。`image` 欄位目前留空，可填入已取得使用授權並放在專案中的圖片路徑；正式版也可增加音檔欄位，放入教師或學生自行錄製的演奏音檔。

文化資料是適合學生閱讀的初步文字，正式教學前建議由授課教師依課程教材及地方文化資料再確認、補充。
