# cozy-farm-web — Cozy Farm 公開版部署包

把 Cozy Farm 遊戲客戶端以純靜態站部署到 Cloudflare Workers，多人連線沿用既有即時伺服器。

## 架構

| 部分 | 位置 | 說明 |
| --- | --- | --- |
| 遊戲客戶端（靜態） | 本包 `dist/` → Cloudflare Workers | 公開版建置（PUBLIC_BUILD 旗標）：強制即時模式、無輪詢 |
| 即時伺服器 | `wss://cozy-farm-realtime.onrender.com/ws` | Render Singapore Free；狀態持久化在 Upstash Redis |
| 預計網址 | `https://cozy-farm.owl3918.workers.dev` | 子網域比照 lucas-lab |

即時伺服器**無 Origin 檢查/白名單**（2026-12-07 已以程式碼審查＋本機四種 Origin 實測確認，見 `~/workspace/goals/cozy-farm-game/DEPLOY_PUBLIC.md`），新網域不需改伺服器。

## 首次部署（Lu 的步驟）

**已知限制（2026-12-07 實證）**：Muse 的 GitHub connector 只能推送 UTF-8 文字檔，`dist/` 內的 PNG 圖檔推不上 GitHub。因此本 repo 只保存 `wrangler.toml` 與本說明；`dist/` 改以下列任一方式直接上 Cloudflare：

- **方式 A（Pages 上傳，最簡單、免終端機）**：Cloudflare Dashboard → Workers & Pages → Create → Pages → Upload assets → 專案名 `cozy-farm` → 上傳 Maomao 提供的 `cozy-farm-dist.zip`（內容即 `dist/` 本體）→ Deploy。網址為 `https://cozy-farm.pages.dev`。
- **方式 B（本機 wrangler，沿用 workers.dev 網址）**：在本目錄（含 `wrangler.toml` 與 `dist/`）執行 `npx wrangler login` 後 `npx wrangler deploy`。網址為 `https://cozy-farm.owl3918.workers.dev`。

部署後打開網址驗證能進大廳；第一次連線若遇到 Render 冷啟動，等待畫面約 50 秒後會自動連上。

## 日後更新流程（遊戲改版後重新發佈公開版）

1. 在 Muse 內請 Maomao 以「公開版建置」重新匯出靜態成品（PUBLIC_BUILD 旗標開啟建置），覆蓋本目錄的 `dist/`，並提供新的 `cozy-farm-dist.zip`。
2. 方式 A：在原 Pages 專案 → Create new deployment → 重新上傳 zip。方式 B：再跑一次 `npx wrangler deploy`。
3. 開公開網址驗證版本（大廳/進世界各一次）。

注意：Muse artifact 本體（Lu 自己玩的版本）與公開版是同一份程式、不同建置旗標；artifact 本體行為不受公開版建置影響。公開版玩家與 artifact 即時模式玩家連的是**同一台**即時伺服器、進同一個世界；artifact 輪詢模式的世界則是分開的。

## 檔案

- `dist/` — 公開版靜態成品（由 artifact 管線匯出，勿手改）
- `wrangler.toml` — Workers 設定（name=cozy-farm、assets 指向 dist/)
- `origin-probe.mjs` — Origin 政策驗證探針（歷史紀錄用，平時不需要）
