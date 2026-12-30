# 05 — Worked Case Study: How We Shipped LVS v4.8, v4.9 & Planned v5.0

This case study shows how the workflow operated in practice on the **Laundry Verification System (LVS)** codebase.

---

## Workflow Evolution in This Repository

1. **Early Releases (v1–v11, Nov 2026)**: Single-session plans stored under `docs/superpowers/plans/` and `docs/superpowers/specs/`.
2. **Structured Multi-Agent Era (v3.5–v4.9, Nov–Dec 2026)**: Adopted `.sisyphus/plans/` + `.sisyphus/assignments/` with full `Prometheus -> Explore -> Metis -> Curator -> Momus -> Atlas -> F1–F4` discipline.
   - **v4.8 (`d127dcc`)**: Blind Record Counter Day Close — 4 implementation waves + F1–F4 all `APPROVE`.
   - **v4.9 (`2324457`)**: Multi-Bank & QRPh Payment Reference Unification — 395/395 `bun test` + 278/278 `bun tests/store.test.js`, signed `LaundryPOS.apk` (`versionCode="21"`, `versionName="4.9"`), deployed live on Railway (`705850c1-47c5-4e6d-b17d-e1ea538c0356`), F1–F4 all `APPROVE`.
   - **v5.0 (Momus-Approved Plan Ready for Execution)**: Clean QR Payments (`₱0.00` Fix), `Manager` Role RBAC & Pre-Registered Google Login — 11 work items (`6 pro` / `5 flash`), zero premature code edits.

---

## Real Value Proven by `Metis` & `Momus` on LVS v5.0

Before writing a single line of v5.0 code, the planning review gates prevented **8 high-severity bugs**:

| Gate | Defect Caught Before Coding | Why It Mattered |
|---|---|---|
| `Metis` | `index.html:498` **This Month P&L** card had no `id="dash-pnl-card"`, and `renderDashboard()` (`js/ui/shell.js:1305-1310`) wrote unconditionally to `#dash-revenue` / `#dash-expenses` / `#dash-profit`. | Opening Dashboard as `Manager` would have thrown a `TypeError` and aborted rendering Needs Attention alerts and Loyalty Snapshot. |
| `Metis` | `findStaffByPinHash` (`js/store.js:362-367`) did not reject `null` / `''`. | Passing falsy `pinHash` would have matched a Google-only Manager (`pinHash: null`), creating a PINless login bypass. |
| `Metis` | `LVSSync.push()` debounces by `1500ms` (`js/sync.js:18`). | Adding a Manager email and logging out within 1.5s would kill the timer before SQLite synced, causing `POST /api/auth/google` to return `403`. |
| `Metis` | Google `tokeninfo` returns `"email_verified": "true"` and `"exp"` as strings, and `sw.js` lacked an origin check. | Strict `=== true` would reject valid Google logins, and `sw.js` would intercept `accounts.google.com/gsi/client` into broken offline SWR. |
| `Metis` | `close.js:1111-1162` rendered `Unlock Morning/Closing` with zero role check. | A Manager could have unlocked and overwritten locked shift cash counts or changed machine odometer baselines. |
| `Momus` (Pass 1) | `tests/v40-admin-loyalty-cycle-mode.test.js` Suite 7 seeded an `attendant` before clicking `#close-cycle-mode-tabs`. | Locking cycle-mode switching to Admin without adding `v40` to Task `3.1` `Files Owned` would have broken CI. |
| `Momus` (Pass 1) | `shell.js:1638-1655` (`#dash-alert-queue`, `#dash-alert-rewards`) and `shell.js:1125` (`switchTab()` portal button label) were missed. | Manager clicking queue/rewards alerts would have hit `'Admin only'`, and returning to Counter would have relabeled `'Manager Portal'` back to `'Admin Dashboard'`. |
| `Momus` (Pass 1) | Plan cited `data-k` instead of `data-key` (`index.html:38-49`) and a non-existent `tests/server-receipt-ocr.test.js`. | Fixed before execution so every file, attribute, and line reference matched the repository 100%. |

---

## Permanent Repository Invariants Enforced Across Every Release

Every plan in LVS embeds these hard guardrails into `Metis`, `Task 3.1`, `Task 4.1`, and `F1–F4`:

1. **Strict ES5 in Browser `js/**/*.js`**: Verified via `new Function(src)` + stripped-source ES6 regexes (no `const`, `let`, `=>`, template literals, `Object.assign`, spread `...`, or `class`).
2. **Schema Stability**: `SCHEMA_VERSION` stays `7` (`js/store.js:14`) with additive, backward-compatible fields.
3. **Zero Emojis & Zero Inline `on*=`**: Checked by regex (`\p{Extended_Pictographic}`) across HTML, CSS, JS, TS, tests, and git commit messages; all dynamic HTML escaped via `U.esc()` or `.textContent`.
4. **2-Part `versionName` & Synchronized Pins**: `sw.js` `CACHE_NAME` (`lvs-cache-vNN`), `AndroidManifest.xml`, and `build_apk.py` stay monotonically bumped and strictly equal (2-part `X.Y` format required by `v40`/`v41` tests).
5. **Pinned Android Keystore**: `LaundryPOS.apk` must verify via `apksigner verify --print-certs` against SHA-256 `84956b51af5712cf4a8c8ac458bee6a69bf7df9cdee18c2e2c8199e877c04989`.
6. **Zero Live External APIs in Tests**: External HTTP calls (Gemini OCR, PhilSMS, Google `tokeninfo`) are always mocked via injected `fetchFn` or `Bun.spawn --preload`.

---

## Where These Examples Live in the Repository

When browsing inside the full LVS repository, you can inspect the actual generated planning artifacts at:
- **v4.9 Shipped Plan**: `.sisyphus/plans/v49-multi-bank-qr-ref-unification.md`
- **v5.0 Approved Plan**: `.sisyphus/plans/v50-qr-clean-manager-google-login.md`
- **v5.0 Curator Assignments**: `.sisyphus/assignments/v50-qr-clean-manager-google-login.md`
