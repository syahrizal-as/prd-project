# PRD — API Client Desktop (Tauri) — Fase 1: MVP + Git Sync Built-in

## 1. Metadata

| Field | Nilai |
|---|---|
| Versi | 0.1 |
| Tanggal | 2026-12-31 |
| Status | Draft — scaffolding backend Rust sudah berjalan, frontend belum |
| Produk | API Client Desktop (alternatif Postman/Insomnia, self-hosted-free) |
| Repo | `/opt/data/projects/api-client-desktop` (belum di-`git init`) |
| Pemilik | Izal |
| Target tahap | Fase 1 dari 4 (lihat roadmap di `api-client-architecture.md`) |

## 2. Ringkasan Eksekutif

API client desktop (mirip Postman/Insomnia) yang sync collection-nya lewat **Git**, bukan akun
cloud pihak ketiga — collection = folder JSON biasa, sync = commit + push/pull ke repo Git milik
user sendiri (GitHub/GitLab). Prinsip desain: **tanpa backend/akun buatan sendiri** di Fase 1 —
desktop app bicara langsung ke Git remote (via `git2`/libgit2) dan ke API target (via `reqwest`),
tanpa server perantara.

## 3. Latar Belakang & Kondisi As-Is

| Komponen | Lokasi | Status |
|---|---|---|
| Scaffold Tauri (React+TS+Vite) | `src/`, `vite.config.ts`, `package.json` | Default template `npm create tauri-app`, belum diubah |
| Format collection (model data) | `src-tauri/src/collection.rs` | Implementasi lengkap: `RequestFile`, `Environment`, `WorkspaceManifest`, `list_requests`/`save_request` |
| Git sync | `src-tauri/src/git_sync.rs` | Implementasi lengkap via `git2`: `open_or_init`, `commit_all`, `pull` (fast-forward only), `push`, `set_remote`, `sync_now` |
| Eksekusi HTTP request | `src-tauri/src/http_client.rs` | Implementasi lengkap via `reqwest`: interpolasi `{{var}}`, method/header/query/body (json/raw/form) |
| Tauri commands (bridge Rust↔JS) | `src-tauri/src/lib.rs` | 6 command terdaftar: `greet`, `list_requests`, `save_request`, `send_request`, `git_configure_remote`, `git_sync_now` |
| UI (React) | `src/App.tsx` | Masih halaman default "Welcome to Tauri + React" — **belum ada UI nyata** |
| Build lokal | — | **Gagal di host Hermes**: `cargo check` error `glib-2.0 not found` (Tauri Linux butuh GTK3/WebKitGTK system libs; Hermes tidak punya `sudo`/`apt install`) |
| Repo Git | `/opt/data/projects/api-client-desktop` | Belum `git init` — bukan git repo sama sekali saat ini |

## 4. Tujuan / Non-Tujuan

**Tujuan Fase 1:**
- Desktop app jalan sebagai single binary, bisa: buat/edit/simpan request, eksekusi request,
  lihat response, dan sinkron folder collection ke repo Git (commit+pull+push) lewat 1 tombol.
- Format file collection final dan stabil sebelum Fase 2+ (Web) dibangun di atasnya.

**Non-Tujuan Fase 1** (ditunda ke fase berikutnya):
- Backend proxy (Rust+axum) — Fase 3.
- Web app — Fase 4.
- Resolusi merge conflict otomatis (collection) — MVP hanya fast-forward, konflik = manual.
- Keychain OS untuk credential Git (disebut di komentar kode `git_sync.rs` sebagai "wired in
  later") — Fase 1 credential dioper eksplisit dari UI tiap sync.
- GraphQL/WebSocket/gRPC request type (field `body.mode` sudah menyediakan slot `"graphql"` tapi
  belum ada executor-nya).

## 5. Pengguna

Single-user / small-team developer yang sudah familiar Git (bukan non-teknis). Tidak ada role/
permission system di Fase 1 — siapa pun yang punya akses repo Git = punya akses penuh collection.

## 6. Konsep Inti

| Konsep | Keterangan |
|---|---|
| Workspace | Satu folder lokal = satu repo Git = satu "project" collection |
| Request | Satu file JSON di `requests/<group>/<slug>.json` |
| Environment | Satu file JSON di `environments/<nama>.json` (plain var, bukan secret) |
| Secret override | File `*.secrets.json` — ada di disk, **di-`.gitignore`-kan otomatis**, tidak pernah ke-commit |
| Sync | `git_sync_now`: commit all → pull (fast-forward) → push. Diverge = berhenti, minta user selesaikan manual |

## 7. User Stories

1. Sebagai user, saya membuka folder lokal kosong sebagai workspace baru → app otomatis `git init`
   + bikin `.gitignore` default.
2. Sebagai user, saya menambahkan remote GitHub ke workspace saya → selanjutnya tombol "Sync" aktif.
3. Sebagai user, saya membuat/mengedit request (method, URL, header, query, body) lalu Save →
   tersimpan sebagai file JSON di folder yang benar.
4. Sebagai user, saya klik "Send" → request dieksekusi langsung (tanpa proxy), saya lihat status,
   waktu, ukuran, header, dan body response.
5. Sebagai user, saya klik "Sync" → perubahan lokal ter-commit, ter-pull (ff), ter-push; kalau
   repo lain sudah diverge, saya diberi tahu untuk resolve manual (bukan auto-merge).

## 8. Functional Requirements

| # | Perilaku | Validasi/Default | Edge case |
|---|---|---|---|
| FR1 | `list_requests(workspace_root)` scan rekursif `requests/**/*.json` | File korup (JSON invalid) → request itu **gagal total** (`serde_json::from_str` propagates error) — **gap**: harus skip+log, bukan gagalkan seluruh list | Folder `requests/` belum ada → return list kosong (sudah ditangani) |
| FR2 | `save_request(workspace_root, group, req)` tulis file `<slug(name)>.json` di `requests/<group>/` | Nama request di-slug (lowercase, non-alnum → `-`) jadi nama file | **Gap**: dua request dengan nama sama (slug sama) di group sama akan **saling timpa diam-diam** — perlu cek collision atau pakai `id` di nama file |
| FR3 | `send_request(req, env_vars)` eksekusi langsung via `reqwest`, interpolasi `{{var}}` di url/header/query/body-raw | Default timeout: **belum diset** (`reqwest::Client::builder().build()` polos) — **gap**: request yang hang akan menggantung UI tanpa batas | Response non-UTF8 / biner besar → `.text()` bisa gagal/lambat — perlu cek content-type sebelum decode sebagai text |
| FR4 | `git_configure_remote` set/replace `origin` | Idempoten (replace jika sudah ada) | — |
| FR5 | `git_sync_now`: commit (jika ada perubahan) → pull ff-only → push | Tidak ada remote → sukses "local commit only", tidak push | Diverged → **berhenti sebelum push**, status `DivergedNeedsManualMerge`, perubahan lokal **sudah ter-commit** (aman, tidak hilang) |
| FR6 | Auth Git: SSH agent (default) / SSH key eksplisit+passphrase / HTTPS token | Default `SshAgent` kalau `kind` tidak dikenali | Private key path salah / passphrase salah → error `git2::Error` dipropagate ke UI sebagai string |
| FR7 | **(belum ada)** UI React nyata: sidebar collection tree, request builder (method/url/headers/query/body tab), response viewer, panel Git sync+auth config | — | — |

## 9. Flowchart

```mermaid
flowchart TD
    A["Buka folder workspace"] --> B{"Sudah git repo?"}
    B -->|Tidak| C["git init + tulis .gitignore default"]
    B -->|Ya| D["Buka repo apa adanya"]
    C --> E["Load requests/ + environments/"]
    D --> E
    E --> F["User edit request di UI"]
    F --> G["Save -> tulis file JSON"]
    G --> H{"User klik Sync?"}
    H -->|Ya| I["commit_all"]
    I --> J{"Ada remote origin?"}
    J -->|Tidak| K["Selesai: local commit only"]
    J -->|Ya| L["pull fast-forward"]
    L --> M{"Diverged?"}
    M -->|Ya| N["STOP - minta resolve manual"]
    M -->|Tidak| O["push ke origin"]
```

```mermaid
sequenceDiagram
    participant UI as React UI
    participant Cmd as Tauri Command
    participant Git as git2 (libgit2)
    participant Remote as Git Remote

    UI->>Cmd: git_sync_now(branch, auth, message)
    Cmd->>Git: commit_all()
    Git-->>Cmd: Some(sha) | None
    Cmd->>Git: pull(branch, auth)
    Git->>Remote: fetch
    Remote-->>Git: refs
    alt fast-forward
        Git-->>Cmd: FastForwarded
        Cmd->>Git: push(branch, auth)
        Git->>Remote: push refspec
        Cmd-->>UI: SyncReport{pushed:true}
    else diverged
        Git-->>Cmd: DivergedNeedsManualMerge
        Cmd-->>UI: SyncReport{pushed:false, note:"resolve manual"}
    end
```

## 10. NFR

| Aspek | Target Fase 1 |
|---|---|
| Timeout HTTP request | **Belum ada — harus ditambahkan** (rekomendasi default 30s, bisa diubah per-request) |
| Observability | Tidak ada logging terstruktur — cukup `println!`/error string ke UI untuk MVP |
| Security | Secret tidak pernah ditulis ke file yang di-commit (`*.secrets.json` gitignored); credential Git dioper dari UI tiap sync (belum di-OS-keychain) |
| Platform | Linux (butuh GTK3+WebKitGTK), Windows (WebView2), macOS (WKWebView) — **build Linux saat ini butuh `libglib2.0-dev`, `libgtk-3-dev`, `libwebkit2gtk-4.1-dev`, `libsoup-3.0-dev`, `librsvg2-dev` + sudo** |

## 11. Data Model (ringkasan, lihat `collection.rs` untuk detail field)

```json
// requests/<group>/<slug>.json
{
  "id": "uuid-v4",
  "name": "Get User",
  "method": "get",
  "url": "{{base_url}}/users/{{id}}",
  "headers": [{"key": "Authorization", "value": "Bearer {{token}}", "enabled": true}],
  "query": [],
  "body": {"mode": "none"},
  "meta": {}
}
```

```json
// environments/dev.json
{"name": "dev", "variables": {"base_url": "https://api-dev.example.com", "token": "xxx"}}
```

## 12. Status Build & Blocker

- **Build gagal di host Hermes**: `cargo check` → `glib-sys` build script gagal, `glib-2.0 not
  found` via `pkg-config`. Tauri di Linux mandatory butuh GTK3/WebKitGTK system libraries.
- **Hermes tidak punya `sudo`/akses `apt install`** di host ini — tidak bisa memasang dependency
  sistem yang dibutuhkan. Build & run end-to-end **harus dilakukan di mesin dev Izal sendiri**
  (atau CI/runner yang punya libs itu), bukan di host Hermes.
- Implikasi: saya (Hermes) bisa terus menulis/mengubah kode Rust+React, tapi **tidak bisa
  memverifikasi dengan `cargo build`/`tauri dev` secara langsung** di sini — verifikasi
  kompilasi perlu dilakukan di sisi Izal atau lewat CI terpisah.

## 13. Acceptance Criteria (Fase 1)

- [ ] `cargo build` sukses di mesin dengan system deps lengkap.
- [ ] `tauri dev` membuka window, bisa pilih folder workspace.
- [ ] Buat request baru → tersimpan sebagai file JSON di lokasi yang benar → muncul di sidebar.
- [ ] Klik Send → response (status/header/body/durasi) tampil di panel kanan.
- [ ] Set remote GitHub (SSH key) → klik Sync → commit baru muncul di `git log` lokal dan di
  remote (verifikasi `git log origin/<branch>`).
- [ ] Edit sama file dari 2 clone berbeda tanpa sync → sync kedua mendapat `DivergedNeedsManualMerge`,
  tidak ada data hilang (commit lokal tetap ada).

## 14. Risiko & Mitigasi

| Risiko | Mitigasi |
|---|---|
| Request/sync tanpa timeout bisa menggantung UI | Tambahkan timeout di `reqwest::Client::builder().timeout(...)` sebelum lanjut ke UI |
| Save request dengan nama sama saling timpa diam-diam | Cek collision file sebelum overwrite, atau sertakan `id` pendek di nama file |
| File JSON korup bikin seluruh `list_requests` gagal | Ubah jadi skip-per-file + kumpulkan error, jangan propagate ke seluruh list |
| Tidak bisa build/verify di Hermes | Semua verifikasi kompilasi dilakukan di mesin Izal; Hermes hanya menulis kode dan review statis |

## 15. Pertanyaan Terbuka

1. Target OS prioritas Fase 1: Linux dulu (dev machine Izal) atau sekalian cross-platform build?
2. Auth Git default yang mau dipakai sehari-hari: SSH agent, atau HTTPS token (lebih gampang di
   Windows)?
3. Kapan keychain OS (`keyring` crate) untuk credential Git masuk — Fase 1 atau ditunda?

## 16. Definisi Selesai (Fase 1)

Semua Acceptance Criteria §13 lolos di mesin Izal, UI React sudah menggantikan template default
(sidebar + request builder + response viewer + panel Git sync), dan 3 gap di §8 (FR1 skip-file,
FR2 collision nama, FR3 timeout) sudah di-patch.
