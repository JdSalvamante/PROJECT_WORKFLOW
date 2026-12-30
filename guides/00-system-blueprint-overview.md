# 00 — System Blueprint: From Idea to Production POS

Start here if you are reading this folder to understand how the **Laundry Verification System (LVS)** was designed, engineered, packaged, and deployed to production.

---

## 1. The Real-World Problem We Built For

A physical laundry + cafe shop needs daily accountability on low-cost Android phones/tablets with unstable internet:
- **Prevent unrecorded machine runs**: Staff tap a machine, confirm payment (Cash or QR/GCash/Maya/InstaPay), and cannot silently edit or delete records afterward.
- **Stop cash & QR discrepancies**: Blind per-shift cash drawer counts, receipt reference verification (AI photo OCR + offline fallback), and end-of-day reconciliation against physical machine cycle counters.
- **Run everything in one counter app**: Self-service laundry, Full Service bundles, side supplies inventory, Cafe POS, serialized loyalty stamp cards, expense receipts, and thermal USB receipt printing.
- **Work 100% offline, sync automatically online**: Zero lost transactions when shop Wi-Fi drops, with instant multi-device sync and Telegram day-close reports when connected.

### What the Live App Looks Like

| Counter Operations | Owner Oversight |
| :---: | :---: |
| ![Counter POS](../assets/screenshots/02-counter-pos.png) | ![Admin Dashboard](../assets/screenshots/03-admin-dashboard.png) |
| *Attendant Counter POS (`Log Use`, Cafe, Record Counter, Expenses)* | *Owner Dashboard Overview & Live Tallied Revenue* |

---

## 2. Architecture & Tech Stack Choices

```mermaid
flowchart LR
    subgraph Client["Counter Tablet / Phone (Offline-First)"]
        UI["Vanilla ES5 SPA (index.html + js/ui/*)"]
        ST["Local Store (js/store.js -> localStorage)"]
        SW["PWA Service Worker (sw.js)"]
        APK["Android WebView APK (USB Printer + Self-Update)"]
    end

    subgraph Cloud["Railway Cloud (Single Docker Container)"]
        SRV["Bun HTTP Server (server/index.ts)"]
        DB["SQLite Database (sync table)"]
    end

    subgraph External["External APIs (Server-Side Only)"]
        GEM["Gemini Vision API (Receipt & Counter OCR)"]
        TG["Telegram Bot API (Day-Close Summaries)"]
        GOOG["Google tokeninfo (Admin/Manager Sign-In)"]
    end

    UI <--> ST
    UI <--> SW
    APK --> UI
    UI <-- "Debounced + Live Sync (/api/data, /api/rev)" --> SRV
    SRV <--> DB
    SRV --> GEM
    SRV --> TG
    SRV --> GOOG
```

### Why Each Technology Was Chosen
- **Zero-build Vanilla ES5 Frontend (`index.html`, `css/styles.css`, `js/`)**: Opens directly from disk or inside an offline Android WebView (`file:///android_asset/index.html`) with zero bundler overhead, tiny footprint, and maximum compatibility across older shop Android devices.
- **Offline-First Local Store (`js/store.js`)**: Every mutation writes immediately to `localStorage` (`lvs.data.v1`) with monotonic revision numbers (`meta.rev`) and additive schema migrations (`SCHEMA_VERSION = 7`).
- **Bun + SQLite Single-Container Backend (`server/index.ts`, `Dockerfile`)**: One lightweight `oven/bun:1` container serves static files, multi-device JSON state sync, AI receipt/counter OCR, Telegram alerts, and server-side auth verification—simple to host on Railway with near-zero ops overhead.
- **Custom Python Android APK Builder (`build_apk.py`)**: Wraps the exact same web app in a native Android WebView with USB ESC/POS thermal receipt printing and in-app self-update checks, signed with a pinned keystore.
- **Strict Test Harness (`bun test`)**: Runs hundreds of store, DOM VM, mocked-server, and static guardrail tests in seconds without needing heavy external databases or live paid API calls.

---

## 3. Repository Map

| Path | Responsibility |
|---|---|
| `index.html`, `css/styles.css` | Single-page application markup and responsive desktop/mobile styling |
| `js/store.js` | Core business logic, financial/reconciliation math, loyalty, inventory, CSV/workbook data |
| `js/auth.js` | PIN hashing (SHA-256), session storage, and auth API helpers |
| `js/sync.js` | Background multi-device sync (`init`, debounced `push`, live polling `checkNow`) |
| `js/ui/shell.js` | Role-based access control (RBAC), tab/portal routing, login screen, dashboard |
| `js/ui/views/*.js` | One view module per tab (`log`, `cafe`, `counter`, `expenses`, `restock`, `loyalty`, `close`, `machines`, `reports`, `expenses-qr`) |
| `js/ui/payment.js`, `js/ui/receipt.js` | Payment confirmation, OCR photo capture, and 58mm/80mm thermal receipt layout |
| `server/index.ts` | Bun HTTP server, SQLite sync storage, Gemini OCR proxy, Telegram webhook, auth verification |
| `sw.js`, `manifest.webmanifest` | Offline PWA caching (`lvs-cache-vNN`) and installable web app manifest |
| `android-app/`, `build_apk.py` | Native Android WebView shell, USB printer bridge, and automated APK build/signing script |
| `tests/*.test.js` | Automated store, DOM VM RBAC, mocked server, and static guardrail test suites |
| `Dockerfile` | Production container image (`oven/bun:1`) for Railway deployment |

---

## 4. Product Evolution (Iterative Releases)

Rather than building everything in one risky big bang, the system evolved through disciplined, test-verified releases:

1. **v1–v3 (Core Counter POS & Verification)**: One-tap machine logging, Staff PINs, Cash/GCash confirmation, Day Close reconciliation, and CSV exports.
2. **v4–v11 (Full Shop Operations)**: Multi-device Bun+SQLite sync, Cafe POS, Full Service queue, side-product inventory ledger, camera receipt/counter OCR, serialized loyalty cards, and Android USB printing APK.
3. **v4.0–v4.7 (Owner Audit & Polish)**: Dedicated Admin Dashboard portal, Cycle Verification Modes (Odometer vs Daily), Expense receipt proof, payment attribution across shifts, and Expenses & QR audit view.
4. **v4.8–v4.9 (Field Hardening)**: Blind per-shift Record Counter cash locks and unified Multi-Bank / QRPh reference validation (`395/395` `bun test` + `278/278` store tests passing live on Railway).
5. **v5.0 (Planned & Verified)**: Zero-row QR cleanup, restricted `Manager` role RBAC, and split `Staff PIN` | `Login with Google` pre-registered authentication.

---

## Where to Read Next
- To see **how we used AI agents and skills to plan each release** before writing code: read [01-planning-pipeline.md](./01-planning-pipeline.md).
- To see **how changes go from local code to live production & signed Android APK**: read [06-production-and-deployment-playbook.md](./06-production-and-deployment-playbook.md).
