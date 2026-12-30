# Arsitektur API Client (Insomnia/Postman-like) — Git Sync Based

## 1. Keputusan Inti

**Masalah:** Butuh fitur sync collection API antar device/tim, tanpa akun+server sendiri (beban infra).

**Opsi yang dipertimbangkan:**

| Opsi | Infra Dibutuhkan | Kompleksitas | Catatan |
|---|---|---|---|
| Account-based sync (ala Postman Cloud) | Backend auth + DB + server | Tinggi | Harus maintain akun, auth, database sendiri |
| **Git-based sync (ala Insomnia Git Sync)** ✅ | Repo Git (GitHub/GitLab) | Rendah-Sedang | Collection = file JSON/.http, sync = `git push/pull` |

**Kenapa Git-based menang:**
- Tidak perlu bangun backend akun/auth/database → gratis infrastruktur
- Collection = file lokal (JSON/.http) di folder → konsisten dengan prinsip "file lokal, no account"
- User (Izal) sudah familiar Git

---

## 2. Flowchart Keputusan Arsitektur

```mermaid
flowchart TD
    A[Butuh sync collection API] --> B{Account+Server sendiri?}
    B -->|Ya| C[Bangun backend auth+DB\nTinggi effort, infra cost]
    B -->|Tidak, pakai Git| D[Collection = file JSON/.http]
    D --> E[Sync via git push/pull]
    E --> F{Platform target?}
    F -->|Desktop| G[Tauri: git2/libgit2 langsung\nNo backend needed]
    F -->|Web Browser| H[Browser tidak bisa git clone/push langsung]
    H --> I[Perlu backend proxy kecil\nRust + axum]
```

---

## 3. Kendala Teknis Versi Web

Browser punya 2 limitasi fundamental:

1. **Git operations** — browser tidak bisa `git clone/push` langsung ke GitHub tanpa backend proxy
2. **CORS / eksekusi API request** — browser tidak bisa hit API sembarang origin. Postman/Insomnia web sebenarnya proxy request lewat agent/server, bukan fetch langsung dari browser

```mermaid
flowchart LR
    subgraph Browser["Web App (React)"]
        UI[UI Components]
    end
    UI -->|HTTP API call| Backend[Backend Proxy\nRust/axum]
    Backend -->|1. Proxy eksekusi request API| TargetAPI[Target API\napapun yg ditest user]
    Backend -->|2. Proxy git sync| GitRemote[GitHub/GitLab Repo]
```

---

## 4. Arsitektur 3 Komponen

```mermaid
flowchart TD
    subgraph Desktop["1. Desktop App (Tauri)"]
        D1[git2/libgit2 — git langsung]
        D2[reqwest — eksekusi request langsung]
        D3[No server dibutuhkan]
    end

    subgraph Backend["2. Backend Kecil (Rust + axum)"]
        B1[Proxy eksekusi request API]
        B2[Proxy git sync]
        B3[Dihosting di server sendiri]
    end

    subgraph Web["3. Web App (React)"]
        W1[Reuse UI yang sama dari Tauri]
        W2[Panggil Backend #2 via API]
    end

    Web -->|calls| Backend
    Desktop -.->|UI code reused by| Web
```

### Detail tiap komponen

**1. Desktop (Tauri)**
- Git: `git2`/`libgit2` — operasi langsung di filesystem lokal
- Eksekusi HTTP request: `reqwest` — langsung dari app, tanpa CORS issue
- Tidak butuh server sama sekali → paling sederhana, paling cepat dibangun

**2. Backend kecil (Rust, axum)** — hanya untuk versi Web
- Proxy eksekusi request API (supaya browser tidak kena CORS)
- Proxy git sync (clone/push/pull) atas nama user
- Di-host di server milik user sendiri (bukan SaaS pihak ketiga)

**3. Web App (React)**
- Reuse komponen UI yang sama dari Tauri (asumsi: Tauri frontend juga pakai web tech/React)
- Semua operasi berat (git, request eksekusi) dilempar ke Backend #2 via API call

---

## 5. Roadmap / Urutan Kerja

```mermaid
flowchart LR
    P1[Fase 1\nDesktop Tauri MVP\n+ Git Sync built-in] --> P2[Fase 2\nFinalisasi format file\ncollection JSON/.http]
    P2 --> P3[Fase 3\nBangun Backend Proxy\nRust+axum]
    P3 --> P4[Fase 4\nWeb App\nReuse UI + connect ke Backend]
```

**Alasan urutan ini:**
- Mulai dari Desktop dulu → MVP inti (request builder, collection, dsb) + Git sync dari awal, supaya format file collection sudah final/konsisten sebelum dipakai di Web
- Web App tinggal reuse UI + tambah 1 layer backend proxy — bukan dibangun dari nol
- **Hindari** membangun ketiga komponen (Desktop, Backend, Web) bersamaan — risiko scope creep & rework format data

---

## 6. Status Keputusan

- [x] Git-based sync dipilih sebagai mekanisme sync (bukan account+server)
- [x] Arsitektur 3 komponen disepakati (Desktop / Backend proxy / Web)
- [x] Urutan kerja: Desktop → Backend → Web
- [ ] **Pending konfirmasi user:** mulai scaffolding Desktop (Tauri) dengan Git sync built-in dari awal?
