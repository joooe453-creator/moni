# Deploy to Railway (monitor)

## 推薦做法（你的 repo 現況）
你的 repo 根目錄如果不只 `monitor-deploy`，請在 Railway 專案設定中把 **Root Directory** 設成：

`monitor-deploy`

這樣 Railway 才會在正確資料夾執行 `monitor.py` 與讀取 `requirements.txt`。

## 建立 Railway 專案
1. 登入 Railway
2. `New Project` -> `Deploy from GitHub repo`
3. 選你的 `monitor` repo
4. 在服務設定把 `Root Directory` 設為 `monitor-deploy`（如果你的 repo 根目錄不是只有這些檔案）

## 啟動指令
已提供：
- `Procfile`
- `railway.json`

如果你手動填：
- Start Command: `uvicorn monitor:app --host 0.0.0.0 --port $PORT`

## 必填/建議環境變數
先至少填這些：
- `COINGECKO_KEY_MODE=demo`
- `COINGECKO_API_KEY=<你的 key>`

可選：
- `BINANCE_API_KEY=<你的 key>`
- `BINANCE_API_SECRET=<你的 secret>`
  - 目前只用於 auth probe（測試有沒有連得進 Binance Futures），不保證能解區域/IP 限制

不要填（除非你真的有可用方案）：
- `COINGLASS_API_KEY`（你目前會回 `Upgrade plan`）

## 部署後檢查
- 網站首頁：`https://<your-railway-domain>`
- 健康檢查：`https://<your-railway-domain>/healthz`

## 你目前的預期
- 如果 Railway 的出口 IP 沒被 Binance 擋：Binance 欄位會有資料
- 如果仍被擋：狀態列會顯示 `451`，但 CoinGecko 列表仍會正常顯示
