# 澳門學界數學比賽（高中組）20 天備考衝刺互動網站

本專案為純靜態零建置（Zero-Build）網頁，內建全部 20 天 144 道精選題目與詳解，並提供**分階段發佈與權限控制**：
- **Day 1–15（專題訓練）**：題目自由查看；答案可選擇「按日期自動公佈」或「老師手動指定公佈到第幾天」。
- **Day 16–20（全真模擬營）**：預設完全鎖定（學生無法提前查看），模考後由老師逐卷開放「僅開題目」或「題目＋詳解」。

## 專案目錄結構

```text
macau-math-20day/
├── index.html      # 主網站（內嵌全 20 天 144 題與互動介面）
├── config.js       # 教師發佈排程控制檔（平常只需改這個 15 行檔案！）
├── .nojekyll       # 停用 GitHub Jekyll 預處理
└── README.md       # 部署與操作指南
```

## 3 分鐘部署到 GitHub Pages

1. 登入 GitHub 建立公開 Repository（例如 `macau-math-20day`）。
2. 將解壓後的 `index.html`、`config.js`、`.nojekyll`、`README.md` 全部上傳並按 **Commit changes**。
3. 進入 **Settings → Pages**，在 Branch 選擇 `main` 與 `/ (root)` 儲存，約 1 分鐘即可取得公開網址。

## 老師日常 10 秒公佈答案／解鎖模擬卷

1. 在網站點右上角「教師模式」並輸入密碼（預設 `2026`，可在 `config.js` 修改）→ 點擊「發佈管理」調整開關並即時預覽。
2. 點擊「複製 config.js」或「下載 config.js」，回到 GitHub 網頁點開 `config.js` 按右上角鉛筆圖示貼上並 **Commit**，約 1 分鐘內全班學生畫面立即同步更新！
