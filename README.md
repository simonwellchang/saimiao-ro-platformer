# 賽喵喵之普隆德拉的裂隙

玩家自製的非官方免費同人作品，沒有廣告也沒有內購。本作與 Gravity Co., Ltd.、Lee Myoung-Jin（studio DTDS）及其授權方無任何關聯，亦未獲其贊助或認可。Ragnarok Online 及其角色、圖像與音樂皆為各自權利人所有。© Gravity Co., Ltd. & Lee Myoung-Jin (studio DTDS).

目前版本：v0.1.18（含商人／鐵匠／煉金術師、精練藥瓶武器）

這是一個純靜態網頁遊戲，不需要 build，`index.html` 加 `assets/` 資料夾就能跑。以下步驟把檔案放上 GitHub，再用 Render 部署成公開網址。

## 檔案結構

```
index.html      遊戲本體（程式都在這一個檔）
assets/         圖片、音樂、音效素材（約 490 個檔，約 32 MB）
render.yaml     Render 部署設定（已寫好，不用改）
LICENSES.txt    第三方授權說明
README.md       本說明
```

## 第一步：建立 GitHub repo 並上傳

1. 登入 [GitHub](https://github.com)，右上角 **+ → New repository**。
2. Repository name 填例如 `saimiaomiao-rift`，選 **Public**（Render 免費方案連 Public repo 最簡單；Private 也可以，授權時允許 Render 存取即可）。
3. 不要勾選「Add a README file」（本包已經有 README），按 **Create repository**。
4. 上傳檔案（三選一，推薦 A 或 B）：

   **A. GitHub Desktop（推薦，最簡單）**
   - 安裝 [GitHub Desktop](https://desktop.github.com)，登入後 **File → Clone repository**，選剛建的 repo，clone 到電腦。
   - 把本包解壓後的全部檔案（`index.html`、`assets/`、`render.yaml`、`LICENSES.txt`、`README.md`）複製進 clone 下來的資料夾。
   - 回到 GitHub Desktop，左下角填 commit 訊息（例如 `v0.1.18`），按 **Commit to main**，再按上方 **Push origin**。

   **B. git 指令**
   ```bash
   git clone https://github.com/<你的帳號>/saimiaomiao-rift.git
   # 把本包全部檔案複製進 saimiaomiao-rift/ 資料夾後：
   cd saimiaomiao-rift
   git add .
   git commit -m "v0.1.18"
   git push
   ```

   **C. GitHub 網頁上傳（不推薦）**
   - repo 頁面 **Add file → Upload files**，把檔案拖進去。
   - 注意限制：網頁上傳單檔上限 25 MB（本包最大檔約 2.2 MB，沒問題），但一次最多拖 100 個檔案，`assets/` 有約 490 個檔，要分很多批拖，還要保持資料夾結構，很容易漏檔。所以強烈建議用 A 或 B。

5. 上傳完成後，在 GitHub repo 頁面確認根目錄看得到 `index.html`、`assets`、`render.yaml`。

## 第二步：用 Render 部署

1. 登入 [Render](https://render.com)（可用 GitHub 帳號登入）。
2. 右上角 **New + → Static Site**。
3. 選 **Connect a repository**，授權並選擇剛才的 `saimiaomiao-rift` repo。
4. 設定欄位這樣填：
   - **Name**：`saimiaomiao-rift`（會變成網址的一部分）
   - **Branch**：`main`
   - **Build Command**：留空（本包根目錄有 `render.yaml`，Render 也會自動讀它）
   - **Publish Directory**：`.`（一個點，代表 repo 根目錄）
5. 按 **Create Static Site**，等部署完成（第一次約 1–3 分鐘）。
6. 完成後 Render 會給一個網址，格式像 `https://saimiaomiao-rift.onrender.com`，打開就能玩，把這個連結分享給別人即可。

## 之後更新遊戲

1. 把新版檔案覆蓋進 repo 資料夾（`index.html` 和有變動的 `assets/`）。
2. Commit + Push 到 GitHub（GitHub Desktop 或 git 都可）。
3. Render 會自動偵測 push 並重新部署，不用手動操作；到 Render 後台該服務的 **Events / Deploys** 可以看部署進度。
4. 玩家端如果看到舊版，請他們強制重新整理（Ctrl+F5），或等 `assets/` 快取過期（設定為 1 天）。

## 自訂網域（可選）

Render 後台該 Static Site → **Settings → Custom Domains → Add Custom Domain**，填你的網域，再照畫面指示到網域商那邊加 CNAME 紀錄，等驗證通過就有 HTTPS。

## 注意事項

- 遊戲存檔只存在單次遊玩中，重新整理或重開頁面進度會重置（目前設計如此）。
- 標題畫面字型用 Google Fonts，離線或載入失敗時會用系統字型替代，遊戲照常可玩。
- 這是同人作品，公開部署前請自行留意素材權利；免責聲明已寫在遊戲標題畫面底部與本 README 開頭。
