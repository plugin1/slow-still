# 如今也慢（Slow, Still）

> 從前慢，如今也慢。

如今也慢是一個模擬寫信、寄信、收信的網頁 App：寫信沒有復原、不能複製貼上；信依班次、上下班時間、週末、假日和天氣在路上走；收信人收到 email 後親手拆開。

線上版：https://manxin.tail9a311c.ts.net （由團隊成員的電腦提供，不保證長期開著）

這是 NTU「Web APP開發」期末專題的個人留檔副本，放的是能執行的部分（前端、後端、物流時間引擎、共用型別、規格文件）和期末報告。部署設定、其他課程報告、交接文件、AI 協作設定與舊的單檔原型都沒有放進來。

## 署名

- 後端、物流時間引擎、共用型別、單檔原型與原始前端：toolmenj（原專案 `toolmenj/manxin`）
- 手繪美術（`apps/web/public/newart`）：本 repo 擁有者
- 前端改版（接上手繪資產、信封與貼紙、文案）：本 repo 擁有者指揮 AI 協助完成
- 木吉他音效：tonejs-instruments（原始來源 University of Iowa），CC BY 3.0，見 `apps/web/public/newart/木吉他来源.txt`

本專案是團隊作品，程式碼沒有附授權條款，原作者保留其權利；這份副本僅供個人留存。

## 在本機跑

需要 Node 24。沒有 Docker 也可以：後端改用記憶體資料庫（PGlite，每次啟動都是乾淨的範例資料）。

```bash
npm install

# 前後端一起起來（後端 PGlite）：前端 http://localhost:5173、API http://127.0.0.1:3000
npm run dev:all:pglite

# 分開起
npm run dev:api:pglite   # 只有後端
npm run dev:web          # 只有前端（/api 會轉給 127.0.0.1:3000）

# 用 Docker 的 PostgreSQL 16
cp .env.example .env
npm run db:up && npm run db:migrate && npm run db:seed
npm run dev:all
```

- 打開 http://localhost:5173 ，按右上角「快轉」→「登入」，用 `zhe@example.com`（寄件人）或 `wen@example.org`（收件人）登入。
- 開發階段不會真的寄 email。登入連結、開信通知、提醒、退信都在前端的「本機信箱」頁（`/mailbox`）。
- 右上角「快轉」會讓伺服器的時鐘往前走，用來看路程、送達、提醒和退信。

更多細節見 [apps/web/README.md](apps/web/README.md)、[apps/api/README.md](apps/api/README.md)。

## 測試

```bash
npm test          # 物流時間引擎 + API + 前端
npm run typecheck
```

API 測試預設用 PGlite。設定 `TEST_DATABASE_URL` 就改用真的 PostgreSQL 16，並多跑併發測試。

## 專案結構

```
packages/engine/    物流時間引擎（純函式）：發車、上班時間、假日、天氣延遲、送達與提醒、收信狀態
packages/shared/    前後端共用型別
apps/api/           Fastify + PostgreSQL（drizzle），API、排程 worker、寄信介面
apps/web/           Vite + React + TypeScript 前端
docs/               期末報告、產品規格、架構、API、決策紀錄
```

## 文件

- 期末報告：[PDF](docs/期末報告.pdf)、[Word](docs/期末報告.docx)
- [產品規格](docs/PRD.md)
- [架構](docs/architecture.md)
- [API](docs/api.md)
- [決策紀錄](docs/decisions.md)

規格文件是專案當時的紀錄，裡面的舊稱「慢信」指的就是如今也慢；提到的部署設定（Kubernetes、Cloudflare 通道）、舊原型與工作看板沒有放進這份副本。
