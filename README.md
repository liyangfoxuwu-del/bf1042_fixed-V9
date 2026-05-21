# bf1042 V9 — 早餐店點餐系統

V9 是這個教學專案的第三階段，主要升級是把自製 DemoAuth 換成 **Better Auth**，以 session cookie 取代手動傳 `userId`，並支援 Email/Password 登入與 Google OAuth。

**架構：前後端分離部署**
- 前端：Render Static Site（或任何靜態託管）
- 後端：Render Web Service（Bun + Elysia）
- 資料庫：Neon PostgreSQL（schema: `bf_v9`）
- Auth：Better Auth（session cookie）

---

## 本機開發

### 1. 安裝依賴

```bash
bun install
```

### 2. 建立環境變數

```bash
cp .env.example .env
```

後端 `.env` 最少需要填：

```env
PORT=3000
HOST=localhost
STORE_DRIVER=postgres

DATABASE_URL=postgresql://...（Neon pooled URL）
DATABASE_URL_MIGRATION=postgresql://...（Neon direct URL）
PG_SCHEMA=bf_v9

BETTER_AUTH_URL=http://localhost:3000
BETTER_AUTH_SECRET=<至少32字元，產生方式見下方>

# Google OAuth（選填，不填仍可用 email 登入）
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

產生 BETTER_AUTH_SECRET：

```bash
bun -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

前端環境變數（開發時前後端分離，需指定後端位址）：

```bash
echo "VITE_API_BASE_URL=http://localhost:3000" > frontend/.env
```

### 3. 建立資料庫

```bash
bun run db:generate
bun run db:migrate
```

### 4. 啟動

同時啟動前後端：

```bash
bun run dev
```

- 前端：`http://localhost:5173`
- 後端 API：`http://localhost:3000`
- Vite 會自動把 `/api` 代理到後端

只啟動後端：

```bash
bun run dev:backend
```

---

## 部署：Neon 資料庫設定

### 1. 建立 Neon 專案

前往 [console.neon.tech](https://console.neon.tech)，建立專案後取得兩個連線字串：

- **Pooled connection**（`DATABASE_URL`）：用於後端正常查詢
- **Direct connection**（`DATABASE_URL_MIGRATION`）：用於 migration

兩者都在 Neon Dashboard > Connection Details 可以找到，記得選對模式（pooled / direct）。

### 2. 執行 Migration

在本機（帶著 Neon 的 URL）執行一次：

```bash
bun run db:generate
bun run db:migrate
```

這會在 Neon 上建立 `bf_v9` schema 及所有資料表（包含 Better Auth 需要的 4 張表）。

---

## 部署：Render 後端（Web Service）

### 1. 建立 Web Service

- Runtime：**Bun**
- Repository：選你的 repo
- Root Directory：專案根目錄

### 2. Build Command

```bash
bun install
```

### 3. Start Command

```bash
bun backend.ts
```

### 4. Environment Variables

在 Render Dashboard > Environment 填入以下變數：

| 變數 | 值 |
|------|----|
| `PORT` | 由 Render 自動注入，不需設定 |
| `HOST` | `0.0.0.0`（必填，否則外部無法連線） |
| `STORE_DRIVER` | `postgres` |
| `DATABASE_URL` | Neon pooled URL |
| `DATABASE_URL_MIGRATION` | Neon direct URL |
| `PG_SCHEMA` | `bf_v9` |
| `BETTER_AUTH_URL` | `https://你的後端網址.onrender.com` |
| `BETTER_AUTH_SECRET` | 同本機產生的那組 |
| `API_ALLOWED_ORIGIN` | `https://你的前端網址`（部署前端後填入）|
| `GOOGLE_CLIENT_ID` | 見下方 Google OAuth 設定 |
| `GOOGLE_CLIENT_SECRET` | 見下方 Google OAuth 設定 |

> ⚠️ `HOST` 一定要設為 `0.0.0.0`，設成 `localhost` 會導致 Render 無法把流量導進來。

> ⚠️ `BETTER_AUTH_URL` 要填後端的正式網址，Google OAuth callback 會依此組成，填錯會導致 Google 登入失敗。

---

## 部署：Render 前端（Static Site）

### 1. 建立 Static Site

- Repository：同一個 repo
- Root Directory：`frontend/`

### 2. Build Command

```bash
bun install && bun run build
```

### 3. Publish Directory

```
dist
```

### 4. Environment Variables

| 變數 | 值 |
|------|----|
| `VITE_API_BASE_URL` | `https://你的後端網址.onrender.com` |

### 5. 部署完成後

把前端網址填回後端的 `API_ALLOWED_ORIGIN`，讓後端允許跨域請求，填完重新部署後端一次。

---

## 設定 Google OAuth

### 1. 建立 Google Cloud 專案

前往 [console.cloud.google.com](https://console.cloud.google.com)：

1. 建立新專案（或選現有專案）
2. 左側選單 > **API 和服務** > **OAuth 同意畫面**
3. User Type 選 **外部**，填寫應用程式名稱與 email

### 2. 建立 OAuth 憑證

1. **憑證** > **建立憑證** > **OAuth 用戶端 ID**
2. 應用程式類型：**網頁應用程式**
3. 已授權的 JavaScript 來源：
   ```
   https://你的後端網址.onrender.com
   ```
4. 已授權的重新導向 URI：
   ```
   https://你的後端網址.onrender.com/api/auth/callback/google
   ```
5. 建立後取得 **Client ID** 和 **Client Secret**

### 3. 填入 Render 環境變數

把 Client ID 和 Client Secret 填進後端的環境變數，重新部署即可啟用 Google 登入按鈕。

> 注意：本機開發要測 Google OAuth，需另外在 Google Console 加入 `http://localhost:3000` 的授權來源和 callback URI。

---

## 常見問題

**Google 登入後跳回來顯示錯誤**
- 確認 `BETTER_AUTH_URL` 填的是後端網址（不是前端）
- 確認 Google Console 的 Redirect URI 與後端網址完全一致（包含 https）

**登入後重整就登出了**
- 確認前端的 fetch 都有帶 `credentials: "include"`
- 確認後端的 CORS 有設 `access-control-allow-credentials: true`（後端已內建）

**API 回傳 401 Unauthorized**
- Session cookie 不存在或已過期，重新登入即可

**Render 顯示 502 / 服務無法連線**
- 確認 `HOST=0.0.0.0`
- 確認 `DATABASE_URL` 正確，可在 Render logs 看啟動錯誤訊息

**本機 STORE_DRIVER=json（不用 DB）**

如果只是要快速跑起來看前端，可以先跳過 Neon 設定：

```env
STORE_DRIVER=json
BETTER_AUTH_URL=http://localhost:3000
BETTER_AUTH_SECRET=<任意32字元>
```

> 注意：json 模式下 Better Auth 仍需要 `DATABASE_URL`（Better Auth 本身使用 DB 存 session）。若要完全不用 DB，請改用 V7。
