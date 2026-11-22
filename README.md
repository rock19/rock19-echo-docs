# 回響 Echo · 法務說明頁

回響 App 的使用條款與隱私政策，以 GitHub Pages 靜態托管。App 內訂閱頁會直接連結到這裡（Apple 審核指南 3.1.2(c) 要求）。

> 當前狀態（2026-11-22）：已推送到 `rock19/rock19-echo-docs`（`main` = `6a4b5d0`）；GitHub Pages 尚未開啟，三個 URL 仍 404。到倉庫 Settings → Pages 選 `main` / `(root)`，等 1–2 分鐘生效。

## 頁面

| 檔案 | 用途 | 公開網址 |
|---|---|---|
| `index.html` | 說明首頁（可作 Support URL） | https://rock19.github.io/rock19-echo-docs/ |
| `terms.html` | 使用條款 / EULA（含 ¥12/月訂閱說明） | https://rock19.github.io/rock19-echo-docs/terms.html |
| `privacy.html` | 隱私政策（可作 Privacy Policy URL） | https://rock19.github.io/rock19-echo-docs/privacy.html |

## 首次部署

1. 在 GitHub 建立**公開**倉庫 `rock19/rock19-echo-docs`（GitHub Pages 免費方案需要公開倉庫）。
2. 在本目錄設定遠端並推送：

   ```bash
   git remote add origin git@github.com:rock19/rock19-echo-docs.git
   git push -u origin main
   ```

3. 到倉庫的 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**，資料夾選 **/(root)**
   - 儲存後等 1–2 分鐘。

4. 逐一開啟上表的三個網址，確認沒有 404。

## App 內連結

App 的連結常數在 `Echo/Sources/Services/LegalLinks.swift`：

```swift
static let terms = URL(string: "https://rock19.github.io/rock19-echo-docs/terms.html")!
static let privacy = URL(string: "https://rock19.github.io/rock19-echo-docs/privacy.html")!
```

若 GitHub 使用者名稱或倉庫名稱改變，這兩行必須同步更新。

## 更新條款

- 修改 `terms.html` 或 `privacy.html` 後，記得更新頁面上方的「更新日期」。
- 涉及價格、試用天數、續期規則的變更，要同時檢查：
  - `Echo/Echo.storekit`
  - `Echo/Sources/Views/Subscription/PaywallView.swift`
  - `docs/回响-提审材料.md`
- 全部使用者可見文字使用**繁體中文**。

## App Store Connect

- **Privacy Policy URL**：`https://rock19.github.io/rock19-echo-docs/privacy.html`
- **EULA**：`https://rock19.github.io/rock19-echo-docs/terms.html`（頁面內另附 Apple 標準 EULA 連結）
- **Support URL**：`https://rock19.github.io/rock19-echo-docs/`
