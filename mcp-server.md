# Rancangan & Panduan MCP Server `catatan-keuangan`

Dokumen ini menjelaskan rancangan arsitektur dan langkah-langkah implementasi server **Model Context Protocol (MCP)** baca-saja untuk aplikasi **`catatan-keuangan`** (Next.js 16 + React 19 + Prisma 6 MySQL + NextAuth v5) agar bisa dihubungkan ke **Claude** (`claude.ai` & Claude Code), **ChatGPT**, dan **Gemini biasa** (Gemini CLI / app).

Rancangan ini menggabungkan pelajaran dari implementasi nyata di SapaFlow (`docs/integrasi/04-mcp-claude.md`) dan VMS (`docs/mcp-erp.md`), lalu disesuaikan dengan arsitektur Next.js 16 multi-tenant di repo ini.

---

## 1. Gambaran Besar & Arsitektur

Berbeda dengan SapaFlow yang memisahkan web dan proses MCP menjadi dua binary, `catatan-keuangan` sudah berjalan sebagai satu aplikasi Next.js (`output: "standalone"`). Semua endpoint **dashboard**, **OAuth 2.1**, **metadata `/.well-known/*`**, dan **Streamable HTTP `/mcp`** dilayani oleh aplikasi yang sama.

```mermaid
flowchart LR
    CLAUDE["Claude (claude.ai / Code)"] --> NGINX["Nginx HTTPS (domain aplikasi)"]
    GPT["ChatGPT"] --> NGINX
    GEM["Gemini (CLI / App)"] --> NGINX

    NGINX -- "/mcp (proxy_buffering off)" --> NEXT["Next.js 16 Standalone"]
    NGINX -- "/.well-known/*, /oauth/*, /api/oauth/*" --> NEXT

    NEXT -- "tool baca-saja" --> RPT["lib/server/reporting/reporting.ts"]
    NEXT -- "verifikasi user, bisnis, izin" --> AUTH["lib/server/business.ts + lib/permissions.ts"]
    NEXT --> DB[("MySQL (Prisma 6)")]
    RPT --> DB
    AUTH --> DB
```

| Komponen | Lokasi di `catatan-keuangan` | Peran |
|---|---|---|
| Endpoint MCP | `app/mcp/route.ts` | Streamable HTTP stateless (`runtime = "nodejs"`), mendaftarkan tool baca-saja |
| Metadata PRM (RFC 9728) | `app/.well-known/oauth-protected-resource/**/route.ts` | Mengumumkan `resource`, `authorization_servers`, `scopes_supported` |
| Metadata AS (RFC 8414) | `app/.well-known/oauth-authorization-server/route.ts` | Mengumumkan endpoint OAuth, `CIMD`, `DCR`, `S256`, `offline_access` |
| OAuth 2.1 Endpoints | `app/oauth/{authorize,token,revoke,register}/route.ts` | Validasi client, PKCE `S256`, rotasi refresh token, pencabutan |
| Layar Izin (Consent) | `app/oauth/consent/page.tsx` | User memilih perusahaan (`businessId`) dan menyetujui akses |
| API Manajemen OAuth | `app/api/oauth/requests/[id]/route.ts`, `grants/route.ts` | Detail request, approve/deny, daftar & cabut aplikasi terhubung |
| Logika Bisnis Bersama | `lib/server/reporting/reporting.ts` | Dipakai dashboard & MCP agar angka 100% identik |

---

## 2. Strategi 1 Server untuk 3 AI Client (Non-Enterprise)

Karena targetnya adalah **Claude**, **ChatGPT**, dan **Gemini biasa** (bukan Gemini Enterprise yang memakai `client_id` + `client_secret` manual), kita memakai **OAuth 2.1 Public Client + PKCE `S256` + `offline_access`**, dengan **2 mekanisme pengenalan client**:

| Client | Mekanisme Registrasi OAuth | Redirect URI yang Diizinkan | Catatan |
|---|---|---|---|
| **Claude** (`claude.ai`, Desktop, Claude Code) | **CIMD** (`client_id` = URL JSON metadata) | `https://claude.ai/api/mcp/auth_callback`, loopback `http://localhost:PORT/callback` & `http://127.0.0.1:PORT/callback` | Claude otomatis memilih CIMD selama `client_id_metadata_document_supported: true` dan `"none"` ada di `token_endpoint_auth_methods_supported` |
| **ChatGPT** (Connectors / Apps) | **CIMD** atau **DCR** (RFC 7591) | `https://chatgpt.com/connector_platform_oauth_redirect` (dan pola `/connector/oauth/*` bila dipakai) | Saat setup, pastikan redirect URI resmi ChatGPT masuk allowlist |
| **Gemini biasa** (Gemini CLI / app) | Auto-discovery + **DCR** (RFC 7591) | Loopback `http://localhost:PORT/callback` & `http://127.0.0.1:PORT/callback` (+ callback resmi Google bila terhubung via web/mobile) | Gemini CLI juga mendukung `Authorization: Bearer <token>` statis untuk uji lokal/CI |

> **Catatan ekosistem Gemini consumer:** Gemini CLI sudah langsung jalan dengan discovery standar OAuth MCP + DCR/PKCE. Pada sebagian alur Gemini web/mobile (non-Enterprise), dukungan custom remote MCP masih mengharapkan `registration_endpoint` (DCR), bukan hanya CIMD. Karena itu `POST /oauth/register` disertakan dalam rancangan ini — tetapi **dikunci ketat dengan allowlist redirect URI**.

---

## 3. Alur OAuth 2.1 End-to-End

```mermaid
sequenceDiagram
    participant AI as Claude / ChatGPT / Gemini
    participant MCP as /mcp
    participant AS as /oauth/* & /.well-known/*
    participant U as User di Browser
    participant DB as MySQL (Prisma)

    AI->>MCP: POST /mcp (tanpa token)
    MCP-->>AI: 401 + WWW-Authenticate: Bearer resource_metadata="..."
    AI->>AS: GET /.well-known/oauth-protected-resource/mcp
    AS-->>AI: { resource, authorization_servers, scopes_supported }
    AI->>AS: GET /.well-known/oauth-authorization-server
    AS-->>AI: { issuer, authorization_endpoint, token_endpoint, registration_endpoint, client_id_metadata_document_supported: true, ... }

    alt Client memakai DCR (ChatGPT / Gemini)
        AI->>AS: POST /oauth/register (redirect_uris, token_endpoint_auth_method: "none")
        AS->>DB: Validasi allowlist redirect_uri, simpan oauth_clients (source="dcr")
        AS-->>AI: 201 { client_id, redirect_uris, ... }
    else Client memakai CIMD (Claude / ChatGPT)
        Note over AI,AS: client_id berupa URL HTTPS dokumen metadata
    end

    AI->>U: Buka GET /oauth/authorize (client_id, redirect_uri, code_challenge S256, resource, scope, state)
    AS->>AS: Validasi CIMD (HTTPS + anti-SSRF) atau client DCR + redirect_uri + PKCE S256 + resource==MCP_URL
    AS->>DB: Simpan oauth_auth_requests (status=PENDING, TTL 10 menit)
    AS-->>U: 302 ke /oauth/consent?request=<id>

    U->>AS: Login (bila belum, callbackUrl membawa ?request=<id>)
    U->>AS: Pilih perusahaan (businessId) + klik Izinkan
    AS->>DB: Simpan codeHash (TTL 60 detik), catat AuditEvent oauth.grant
    AS-->>U: { redirect_url dengan code, state, iss }
    U-->>AI: window.location.assign(redirect_url)

    AI->>AS: POST /oauth/token (form-urlencoded: code + code_verifier)
    AS->>DB: Cek PKCE S256, ubah status ke USED atomik, buat access (1 jam) & refresh (30 hari)
    AS-->>AI: { access_token, token_type: Bearer, expires_in, refresh_token, scope }

    AI->>MCP: POST /mcp (Authorization: Bearer <access_token>)
    MCP->>DB: Cek hash, revokedAt, expiresAt, resource==MCP_URL, user & BusinessMember & permission
    MCP->>DB: Catat AuditEvent mcp.tool_call
    MCP-->>AI: content (ringkasan teks) + structuredContent (angka mentah)
```

---

## 4. Prinsip Desain & Keamanan

1. **Angka wajib sama dengan dashboard.** Tool MCP hanya memanggil fungsi yang sudah ada di `lib/server/reporting/reporting.ts`, tidak membuat query akuntansi paralel.
2. **Tahap 1 baca-saja.** Semua tool memakai annotation `readOnlyHint: true` dan `openWorldHint: false`. Tidak ada tool yang membuat/mengubah jurnal, transaksi, atau invoice.
3. **Fail-closed.** Jika `MCP_ENABLED !== "true"`, endpoint `/mcp` dan `/oauth/*` menolak akses (`503` / `404`). Token dev statis (bila dipakai untuk uji lokal) hanya diterima saat `MCP_DEV_TOKENS === "true"`.
4. **Isolasi multi-perusahaan (`businessId`).** Di `catatan-keuangan`, satu user bisa tergabung ke beberapa bisnis lewat `BusinessMember`.
   - User **wajib memilih 1 perusahaan** di layar `/oauth/consent`.
   - `businessId` disimpan di `oauth_auth_requests`, `oauth_access_tokens`, dan `oauth_refresh_tokens`.
   - Tool **selalu mengambil `businessId` dari token**, tidak pernah dari argumen AI.
   - Setiap panggilan tool memvalidasi ulang di DB: user masih ada, `Business.isActive === true`, `BusinessMember` masih ada (atau `systemRole === "superadmin"`), serta permission key di `lib/permissions.ts` masih terpenuhi.
5. **Semua code & token disimpan sebagai hash SHA-256 (`@db.Char(64)`).** Mengikuti pola `PasswordResetToken` di `prisma/schema.prisma`. Teks asli tidak pernah disimpan di DB atau dicatat ke log.
6. **Proteksi CIMD (anti-SSRF).**
   - `client_id` wajib `https://`, tanpa fragment (`#`).
   - Timeout 5 detik, ukuran respons maks 64 KB, tidak mengikuti redirect lintas host.
   - Tolak IP privat, loopback, link-local, dan multicast sampai level `dns.lookup` / koneksi socket (berjalan di `runtime = "nodejs"`).
   - Field `client_id` di JSON harus sama persis dengan URL yang diambil; `token_endpoint_auth_method` kosong atau `"none"`.
7. **Proteksi DCR (`/oauth/register`).**
   - Hanya terima `token_endpoint_auth_method: "none"` (public client wajib PKCE `S256`).
   - Tolak `redirect_uris` di luar allowlist (host resmi `claude.ai`, `chatgpt.com`, dan loopback `http://localhost` / `http://127.0.0.1` / `http://[::1]`).
   - Rate limit per IP (mis. 10 registrasi / 10 menit).
   - Catat `lastUsedAt` / `expiresAt` agar client DCR yang tidak pernah dipakai bisa dibersihkan berkala.
8. **Rotasi refresh token & deteksi reuse.**
   - Authorization code hanya berlaku **60 detik** dan diubah atomik `APPROVED -> USED`. Jika code dipakai dua kali, cabut semua token dari `authRequestId` itu.
   - Refresh token berotasi setiap kali dipakai (`replacedById` diisi). Jika refresh token lama dipakai ulang, cabut seluruh `familyId` dan balas `invalid_grant`.
   - Saat ganti password (`passwordHash` berubah) — pertimbangkan menyimpan `passwordFingerprint` di token (mengikuti `lib/server/business.ts`) atau mencabut semua token OAuth user saat reset/ganti password.
9. **Audit ke `AuditEvent`.** Catat `oauth.grant`, `oauth.revoke`, dan `mcp.tool_call` (nama tool, nama parameter non-rahasia, jumlah baris, durasi). Token, code, dan isi credential tidak pernah dicatat.

---

## 5. Desain Tabel Prisma (MySQL)

Tambahkan 4 model berikut ke `prisma/schema.prisma` (mengikuti konvensi `User.id: Int`, `Business.id: Int`, `tokenHash: @db.Char(64)`):

```prisma
model OAuthClient {
  id           Int                @id @default(autoincrement())
  clientId     String             @unique @map("client_id") @db.VarChar(512)
  source       String             @db.VarChar(20) // "cimd" | "dcr"
  clientName   String             @map("client_name") @db.VarChar(191)
  clientUri    String?            @map("client_uri") @db.VarChar(512)
  logoUri      String?            @map("logo_uri") @db.VarChar(512)
  redirectUris Json               @map("redirect_uris")
  fetchedAt    DateTime?          @map("fetched_at")
  expiresAt    DateTime?          @map("expires_at")
  createdAt    DateTime           @default(now()) @map("created_at")
  authRequests OAuthAuthRequest[]
  accessTokens OAuthAccessToken[]
  refreshTokens OAuthRefreshToken[]

  @@index([source, expiresAt])
  @@map("oauth_clients")
}

model OAuthAuthRequest {
  id            String              @id @db.VarChar(64)
  clientId      String              @map("client_id") @db.VarChar(512)
  redirectUri   String              @map("redirect_uri") @db.VarChar(1024)
  scopes        String              @db.VarChar(512)
  resource      String              @db.VarChar(512)
  state         String?             @db.VarChar(512)
  codeChallenge String              @map("code_challenge") @db.VarChar(128)
  userId        Int?                @map("user_id")
  businessId    Int?                @map("business_id")
  codeHash      String?             @unique @map("code_hash") @db.Char(64)
  status        String              @default("PENDING") @db.VarChar(20) // PENDING | APPROVED | DENIED | USED
  expiresAt     DateTime            @map("expires_at")
  createdAt     DateTime            @default(now()) @map("created_at")
  client        OAuthClient         @relation(fields: [clientId], references: [clientId], onDelete: Cascade)
  user          User?               @relation(fields: [userId], references: [id], onDelete: Cascade)
  business      Business?           @relation(fields: [businessId], references: [id], onDelete: Cascade)
  accessTokens  OAuthAccessToken[]
  refreshTokens OAuthRefreshToken[]

  @@index([expiresAt])
  @@index([userId, businessId])
  @@map("oauth_auth_requests")
}

model OAuthRefreshToken {
  id            Int                 @id @default(autoincrement())
  tokenHash     String              @unique @map("token_hash") @db.Char(64)
  familyId      String              @map("family_id") @db.VarChar(64)
  clientId      String              @map("client_id") @db.VarChar(512)
  userId        Int                 @map("user_id")
  businessId    Int                 @map("business_id")
  authRequestId String?             @map("auth_request_id") @db.VarChar(64)
  scopes        String              @db.VarChar(512)
  resource      String              @db.VarChar(512)
  expiresAt     DateTime            @map("expires_at")
  revokedAt     DateTime?           @map("revoked_at")
  replacedById  Int?                @map("replaced_by_id")
  createdAt     DateTime            @default(now()) @map("created_at")
  client        OAuthClient         @relation(fields: [clientId], references: [clientId], onDelete: Cascade)
  user          User                @relation(fields: [userId], references: [id], onDelete: Cascade)
  business      Business            @relation(fields: [businessId], references: [id], onDelete: Cascade)
  authRequest   OAuthAuthRequest?   @relation(fields: [authRequestId], references: [id], onDelete: SetNull)
  accessTokens  OAuthAccessToken[]

  @@index([familyId])
  @@index([userId, businessId, clientId])
  @@map("oauth_refresh_tokens")
}

model OAuthAccessToken {
  id             Int                @id @default(autoincrement())
  tokenHash      String             @unique @map("token_hash") @db.Char(64)
  clientId       String             @map("client_id") @db.VarChar(512)
  userId         Int                @map("user_id")
  businessId     Int                @map("business_id")
  refreshTokenId Int?               @map("refresh_token_id")
  authRequestId  String?            @map("auth_request_id") @db.VarChar(64)
  scopes         String             @db.VarChar(512)
  resource       String             @db.VarChar(512)
  expiresAt      DateTime           @map("expires_at")
  revokedAt      DateTime?          @map("revoked_at")
  lastUsedAt     DateTime?          @map("last_used_at")
  createdAt      DateTime           @default(now()) @map("created_at")
  client         OAuthClient        @relation(fields: [clientId], references: [clientId], onDelete: Cascade)
  user           User               @relation(fields: [userId], references: [id], onDelete: Cascade)
  business       Business           @relation(fields: [businessId], references: [id], onDelete: Cascade)
  refreshToken   OAuthRefreshToken? @relation(fields: [refreshTokenId], references: [id], onDelete: SetNull)
  authRequest    OAuthAuthRequest?  @relation(fields: [authRequestId], references: [id], onDelete: SetNull)

  @@index([userId, businessId, clientId])
  @@index([expiresAt])
  @@map("oauth_access_tokens")
}
```

> Tambahkan relasi balik `oauthAuthRequests`, `oauthAccessTokens`, `oauthRefreshTokens` pada model `User` dan `Business`.

---

## 6. Spesifikasi Endpoint

### `GET /.well-known/oauth-protected-resource/mcp` (dan `/.well-known/oauth-protected-resource`)
```json
{
  "resource": "https://domain-app/mcp",
  "authorization_servers": ["https://domain-app"],
  "scopes_supported": ["reports:read", "transactions:read", "invoices:read", "offline_access"],
  "bearer_methods_supported": ["header"]
}
```

### `GET /.well-known/oauth-authorization-server`
```json
{
  "issuer": "https://domain-app",
  "authorization_endpoint": "https://domain-app/oauth/authorize",
  "token_endpoint": "https://domain-app/oauth/token",
  "registration_endpoint": "https://domain-app/oauth/register",
  "revocation_endpoint": "https://domain-app/oauth/revoke",
  "response_types_supported": ["code"],
  "grant_types_supported": ["authorization_code", "refresh_token"],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint_auth_methods_supported": ["none"],
  "client_id_metadata_document_supported": true,
  "scopes_supported": ["reports:read", "transactions:read", "invoices:read", "offline_access"]
}
```

Semua URL dihitung dari `APP_URL` (tidak di-hardcode).

### `POST /oauth/register` (DCR terbatas, RFC 7591)
- Menerima JSON: `client_name`, `redirect_uris`, `grant_types`, `response_types`, `token_endpoint_auth_method`.
- Tolak bila `token_endpoint_auth_method` bukan `"none"` (atau kosong).
- Tolak bila ada `redirect_uri` di luar allowlist (host resmi `claude.ai`, `chatgpt.com`, atau loopback `http://localhost` / `http://127.0.0.1` / `http://[::1]`).
- Mengembalikan `201` dengan `client_id` acak (mis. `ck_<random>`), `client_id_issued_at`, `redirect_uris`, `grant_types: ["authorization_code", "refresh_token"]`, `response_types: ["code"]`, `token_endpoint_auth_method: "none"`.

### `GET /oauth/authorize`
Urutan validasi:
1. Cek `client_id`:
   - Jika URL `https://` → ambil & validasi dokumen **CIMD** (anti-SSRF, cache di `oauth_clients`).
   - Jika bukan URL → cari di `oauth_clients` (`source = "dcr"`).
   - Gagal → tampilkan halaman HTML error `400`, **jangan redirect**.
2. Cek `redirect_uri` terhadap `client.redirectUris` (exact match untuk URL publik, **abaikan port** untuk loopback `http://localhost` / `http://127.0.0.1` / `http://[::1]`). Gagal → HTML error `400`, **jangan redirect**.
3. Setelah `redirect_uri` sah, error berikutnya dikembalikan sebagai redirect dengan `error`, `state`, `iss`:
   - `response_type === "code"`
   - `code_challenge` wajib ada, `code_challenge_method === "S256"`
   - `resource === MCP_URL`
   - `scope` hanya dari daftar didukung (kosong → default `reports:read transactions:read invoices:read`)
4. Simpan `OAuthAuthRequest` (status `PENDING`, TTL 10 menit), redirect `302` ke `/oauth/consent?request=<id>`.

### `GET /api/oauth/requests/[id]` & `POST /api/oauth/requests/[id]`
- Memakai sesi NextAuth (`auth()`), mengembalikan `401` bila belum login.
- `GET`: detail nama aplikasi, logo, host redirect, flag `isLoopback`, daftar scope (label Bahasa Indonesia), dan daftar perusahaan aktif user (`BusinessMember`) beserta role-nya.
- `POST` (`{ action: "approve" | "deny", businessId }`):
  - Jika `approve`: validasi user benar-benar anggota aktif `businessId` (atau superadmin), buat code acak 60 detik, simpan `codeHash`, set `status = "APPROVED"`, catat `AuditEvent` `oauth.grant`, kembalikan `{ redirect_url }` berisi `code`, `state`, dan `iss`.
  - Jika `deny`: set `status = "DENIED"`, kembalikan `{ redirect_url }` berisi `error=access_denied`, `state`, dan `iss`.

### `POST /oauth/token`
- Menerima `application/x-www-form-urlencoded` (baca via `new URLSearchParams(await req.text())`).
- Respons JSON dengan header `Cache-Control: no-store` dan `Pragma: no-cache`.
- `grant_type=authorization_code`: cek hash code, belum lewat 60 detik, `client_id` & `redirect_uri` cocok, `VerifyS256(code_verifier, code_challenge)`, `resource` cocok. Update atomik `APPROVED -> USED`.
- `grant_type=refresh_token`: rotasi token & deteksi reuse (`familyId`).
- Refresh token hanya diterbitkan jika scope memuat `offline_access`.

### `POST /oauth/revoke`
- RFC 7009: terima `token` (access atau refresh token), cabut jika ditemukan, selalu balas `200`.

### `POST /mcp` (dan `GET`/`DELETE` sesuai Streamable HTTP)
- Tanpa header `Authorization: Bearer ...` atau token tidak sah → balas `401` dengan:
  ```http
  WWW-Authenticate: Bearer resource_metadata="https://domain-app/.well-known/oauth-protected-resource/mcp", scope="reports:read"
  ```
- Verifikasi token: `revokedAt IS NULL`, `expiresAt > now`, `resource === MCP_URL`, user & `Business.isActive` & `BusinessMember` valid.
- Catat `AuditEvent` (`actorType: "mcp"`, `action: "mcp.tool_call"`, `businessId`, `actorUserId`, `metadata`).

---

## 7. Daftar Tool MCP Tahap 1 (Baca-Saja)

Semua tool: `readOnlyHint: true`, `openWorldHint: false`, format tanggal `YYYY-MM-DD`, angka mentah di `structuredContent` + ringkasan 1 paragraf di `content`.

| Tool | Scope OAuth | Permission `lib/permissions.ts` | Sumber Fungsi yang Dipakai |
|---|---|---|---|
| `daftar_akun` | `reports:read` | `report.index` | `listReportAccounts(businessId)` |
| `laporan_laba_rugi` | `reports:read` | `report.profit_loss` | `getProfitLossReport(businessId, from, to)` |
| `laporan_neraca` | `reports:read` | `report.balance_sheet` | `getBalanceSheetReport(businessId, asOf)` |
| `laporan_arus_kas` | `reports:read` | `report.cash_flow` | `getCashFlowReport(businessId, from, to)` |
| `neraca_saldo` | `reports:read` | `report.trial_balance` | `getTrialBalanceReport(businessId, from, to)` |
| `buku_besar` | `reports:read` | `report.general_ledger` | `getGeneralLedgerReport(businessId, from, to, accountId)` |
| `perubahan_modal` | `reports:read` | `report.index` | `getEquityChangesReport(businessId, year)` |
| `daftar_transaksi` *(opsional)* | `transactions:read` | `transaction.index` | Query Prisma `Transaction` (batas maks 100 baris, filter tanggal/kategori/arah) |
| `ringkasan_invoice` *(opsional)* | `invoices:read` | `invoice.index` | Query Prisma `SalesInvoice` (batas maks 100 baris, ringkasan status bayar/piutang) |

> **Perhatian:** `getGeneralLedgerReport` dan semua fungsi di `lib/server/reporting/reporting.ts` sudah tersedia dan dilengkapi `reportJson()` untuk serialisasi `BigInt` yang aman. Jangan lupa selalu cek permission per tool agar role `sales` atau `staff` tanpa izin laporan tetap ditolak.

---

## 8. Step-by-Step Implementasi

### Langkah 1 — Environment Variable
Tambahkan ke `.env` dan `.env.example`:

```ini
APP_URL=https://domain-app
MCP_ENABLED=false
MCP_URL=https://domain-app/mcp
MCP_DEV_TOKENS=false
OAUTH_ACCESS_TTL=3600
OAUTH_REFRESH_TTL_DAYS=30
```

> Untuk produksi, `APP_URL` wajib `https://` publik dan `MCP_URL=${APP_URL}/mcp`.

### Langkah 2 — Pasang Paket
```bash
npm install @modelcontextprotocol/sdk mcp-handler zod
```

### Langkah 3 — Migrasi Prisma
1. Tambahkan 4 model OAuth (`OAuthClient`, `OAuthAuthRequest`, `OAuthRefreshToken`, `OAuthAccessToken`) ke `prisma/schema.prisma`.
2. Jalankan migrasi:
   ```bash
   npx prisma migrate dev --name add_oauth_mcp_tables
   ```

### Langkah 4 — Modul Inti `lib/oauth/` & `lib/mcp/`
Buat file kecil dan fokus (tanpa abstraksi berlebihan):

- `lib/oauth/config.ts`: baca `APP_URL`, `MCP_ENABLED`, `MCP_URL`, TTL, daftar redirect URI allowlist.
- `lib/oauth/scopes.ts`: konstanta scope & label Bahasa Indonesia untuk UI consent.
- `lib/oauth/pkce.ts`: `verifyS256(verifier, challenge)` memakai `crypto.timingSafeEqual`.
- `lib/oauth/redirect.ts`: pencocokan exact untuk URL publik & port-insensitive untuk loopback, plus `isAllowedDcrRedirectUri`.
- `lib/oauth/cimd.ts`: fetch + validasi + cache dokumen CIMD dengan anti-SSRF (`dns.lookup`, tolak IP privat/loopback/link-local, timeout 5s, maks 64 KB).
- `lib/oauth/tokens.ts`: helper SHA-256 hash, buat authorization code, tukar code (atomik), rotasi refresh token (family revocation), cabut grant.
- `lib/mcp/auth.ts`: verifikasi Bearer token → kembalikan `{ userId, businessId, role, permissions, isSuperadmin, scopes }` + helper `requireMcpPermission(ctx, scope, permissionKey)`.
- `lib/mcp/tools/reports.ts`: registrasi tool laporan yang membungkus `lib/server/reporting/reporting.ts`.
- `lib/mcp/tools/operations.ts`: *(opsional)* `daftar_transaksi` dan `ringkasan_invoice`.
- `lib/mcp/server.ts`: factory `mcp-handler` stateless + audit ke `AuditEvent`.

### Langkah 5 — Route Handler OAuth & MCP
Buat route handler dengan `export const runtime = "nodejs"`:

- `app/.well-known/oauth-protected-resource/route.ts`
- `app/.well-known/oauth-protected-resource/mcp/route.ts`
- `app/.well-known/oauth-authorization-server/route.ts`
- `app/oauth/register/route.ts`
- `app/oauth/authorize/route.ts`
- `app/oauth/token/route.ts`
- `app/oauth/revoke/route.ts`
- `app/api/oauth/requests/[id]/route.ts`
- `app/api/oauth/grants/route.ts`
- `app/mcp/route.ts`

### Langkah 6 — Sesuaikan `proxy.ts` dan Login Redirect
1. Di [proxy.ts](file:///Users/syahrizaldev/Documents/Development/Frelance/asabisa/sistem/catatan-keuangan/proxy.ts):
   - Kecualikan `/.well-known/*`, `/mcp`, `/oauth/authorize`, `/oauth/token`, `/oauth/revoke`, `/oauth/register` dari redirect login (baik lewat `isPublicPage` maupun `config.matcher`).
   - Saat redirect user yang belum login dari halaman `/oauth/consent?request=<id>` ke `/login`, sertakan `callbackUrl=${encodeURIComponent(pathname + search)}`.
2. Di [app/login/actions.ts](file:///Users/syahrizaldev/Documents/Development/Frelance/asabisa/sistem/catatan-keuangan/app/login/actions.ts):
   - Sekarang `redirectTo: "/dashboard"` masih di-hardcode untuk login email/password dan Google.
   - Baca `callbackUrl` dari form/query, **validasi hanya path internal** (diawali `/`, bukan `//`, tanpa `://`), lalu teruskan sebagai `redirectTo` (fallback ke `"/dashboard"`).

### Langkah 7 — Halaman UI
1. **`app/oauth/consent/page.tsx`**:
   - Tampilkan nama & logo aplikasi AI, hostname `redirect_uri` (beri peringatan kuning bila loopback), akun aktif, **dropdown pilih perusahaan** (daftar `BusinessMember` user), daftar izin baca-saja ber-ikon, badge `Baca saja`, tombol **Tolak** dan **Izinkan Akses**.
   - Setelah klik **Izinkan**, panggil `POST /api/oauth/requests/[id]` lalu arahkan browser dengan `window.location.assign(data.redirect_url)` (jangan memakai HTML `<form>` agar tidak terbentur CSP `form-action` di [next.config.ts](file:///Users/syahrizaldev/Documents/Development/Frelance/asabisa/sistem/catatan-keuangan/next.config.ts)).
2. **Halaman `Aplikasi Terhubung`** (di menu Pengaturan):
   - Tampilkan URL MCP (`MCP_URL`) siap salin.
   - Langkah singkat menghubungkan **Claude**, **ChatGPT**, dan **Gemini CLI** + contoh pertanyaan keuangan siap salin.
   - Tabel koneksi aktif (aplikasi, perusahaan, izin, dibuat, terakhir dipakai) dan tombol **Cabut**.

### Langkah 8 — Konfigurasi Nginx (Self-Host Standalone)
Tambahkan di server block HTTPS Nginx:

```nginx
location = /mcp {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_buffering off;
    proxy_read_timeout 300s;
}

location ^~ /.well-known/oauth- {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
}
```

Pastikan firewall/WAF Cloudflare (bila dipakai) tidak memblokir `POST /mcp`, `POST /oauth/token`, `POST /oauth/register`, dan `GET /.well-known/*` dari IP server AI (mis. rentang IP Claude `160.79.104.0/21`).

---

## 9. Jebakan Penting yang Sudah Diketahui

1. **CSP `form-action` di `next.config.ts`:** hanya mengizinkan `'self' https://accounts.google.com`. Untuk kembali ke `claude.ai` / `chatgpt.com` / loopback dari halaman consent, selalu gunakan `window.location.assign(redirect_url)` dari hasil `fetch`.
2. **`proxy.ts` Next.js 16 (bukan `middleware.ts`):** pastikan semua path non-HTML (`/mcp`, `/.well-known/*`, `/oauth/authorize`, `/oauth/token`, `/oauth/revoke`, `/oauth/register`) tidak terkena redirect ke `/login`.
3. **Hardcoded `redirectTo: "/dashboard"` di `app/login/actions.ts`:** tanpa perbaikan `callbackUrl`, alur login Google maupun email/password akan membuang query `?request=<id>`.
4. **Header `WWW-Authenticate` wajib ada pada `401`:** seperti temuan di `go-sdk`, pastikan `/mcp` tanpa token selalu mengembalikan header `WWW-Authenticate: Bearer resource_metadata="..."` (AI client mengabaikannya pada respons `200`).
5. **`trailingSlash` / redirect `308`:** pastikan URL `resource` persis sama dengan yang diketik user (`https://domain-app/mcp`, tanpa slash akhir).
6. **Edge vs Node.js runtime:** semua route OAuth & MCP wajib `export const runtime = "nodejs"` karena butuh Prisma, `crypto`, dan `dns.lookup` (anti-SSRF).
7. **Cabut token saat ganti password / keluar dari perusahaan:** karena token OAuth menyimpan `businessId` dan `userId`, selalu validasi `BusinessMember` saat tool dipanggil dan cabut token saat user ganti password atau dinonaktifkan.

---

## 10. Pengujian (Vitest) & Uji Coba Manual

### Tes Otomatis
- **Metadata:** RFC 9728 (`resource === MCP_URL`) & RFC 8414 memuat `client_id_metadata_document_supported: true`, `registration_endpoint`, `"none"`, `"S256"`, `"offline_access"`.
- **`/mcp` tanpa token:** `401` + header `WWW-Authenticate` valid.
- **DCR:** allowlist menerima `claude.ai`, `chatgpt.com`, dan loopback; menolak domain sembarang & `token_endpoint_auth_method` selain `"none"`.
- **CIMD:** menolak HTTP, fragment, IP privat/loopback, `client_id` mismatch.
- **Authorize & PKCE:** loopback port acak diterima; tanpa `code_challenge` / metode `plain` / `resource` salah ditolak; `code_verifier` salah ditolak; code lewat 60s ditolak; reuse code mencabut token terkait.
- **Refresh token:** rotasi berjalan; memakai ulang token lama mencabut seluruh `familyId` dan membalas `invalid_grant`.
- **Multi-tenant & izin:** token milik bisnis A tidak bisa membaca data bisnis B; role `sales`/`staff` tanpa `report.profit_loss` ditolak pada `laporan_laba_rugi`; user yang dicabut dari `BusinessMember` langsung mendapat `403`/`401`.
- **Akurasi angka:** output `laporan_laba_rugi` & `laporan_neraca` via MCP cocok persis dengan `getProfitLossReport` / `getBalanceSheetReport`.
- **Fail-closed:** `MCP_ENABLED=false` mematikan `/mcp` dan `/oauth/*`.

### Uji Coba di Client Asli
```bash
# Claude Code
claude mcp add --transport http catatan-keuangan https://domain-app/mcp
# lalu di dalam Claude Code: /mcp -> pilih catatan-keuangan -> Authenticate

# Gemini CLI
gemini mcp add --transport http catatan-keuangan https://domain-app/mcp
# lalu jalankan: /mcp auth catatan-keuangan

# MCP Inspector (uji lokal)
npx @modelcontextprotocol/inspector
```

- **claude.ai:** *Customize → Connectors → Add custom connector*, isi `https://domain-app/mcp`, biarkan *"Use Claude's published identity"*, klik **Add** → **Connect**.
- **ChatGPT:** tambahkan custom MCP connector dengan URL `https://domain-app/mcp` (OAuth) lalu ikuti layar izin.

### Contoh Pertanyaan Uji
- *"Berapa laba bersih bulan ini dibanding bulan lalu?"*
- *"Ringkas posisi kas dan bank per hari ini dari neraca."*
- *"Akun beban operasional mana yang paling besar dalam 30 hari terakhir?"*
- *"Tampilkan arus kas masuk dan keluar dari aktivitas operasi kuartal ini."*

---

## 11. Checklist Go-Live

- [ ] Migrasi Prisma tabel `oauth_*` sudah dijalankan di production (`npm run db:migrate:deploy`).
- [ ] `APP_URL` menggunakan `https://` publik dan `MCP_URL=${APP_URL}/mcp`.
- [ ] `MCP_ENABLED=true` dan `MCP_DEV_TOKENS=false`.
- [ ] Blok Nginx `/mcp` (`proxy_buffering off`) dan `/.well-known/oauth-` aktif.
- [ ] Firewall/WAF tidak memblokir `/.well-known/*`, `/oauth/*`, dan `/mcp`.
- [ ] Uji login + pilih perusahaan + cabut akses berhasil di **Claude** (`claude.ai` / Claude Code), **ChatGPT**, dan **Gemini CLI**.
- [ ] `oauth.grant`, `oauth.revoke`, dan `mcp.tool_call` tercatat di `audit_events`.
