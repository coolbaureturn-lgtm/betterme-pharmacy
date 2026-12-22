# Better:me藥局｜臺灣客人專屬訂購網頁

照熊貓藥局（pandapharmacy.github.io）同一套程式建置。

- 客人頁：`docs/index.html`
- 後台：`docs/admin.html`
- 資料庫：Supabase「免稅店發票小程序」專案裡獨立的 `rx` 區塊（`supabase/schema.sql`、`supabase/storage.sql`）；網頁只呼叫 `rx_` 開頭的函式，照片放 `rx-product-images`，不影響發票系統。

## 發布
```
python3 build.py https://zmjczgjyzbatewrukrbj.supabase.co <publishable-key>
git add -A && git commit -m "update" && git push
```
GitHub Pages：Settings → Pages → Branch `main` / 資料夾 `/docs`。
