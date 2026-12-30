# 06 — Production & Deployment Playbook (Local Code -> Live App + Android APK)

This guide covers the exact engineering pipeline used to verify, package, and ship every release from a local workstation to live production.

---

## 1. Local Development & Automated Testing

Before packaging or deploying any change, the entire test suite runs locally with **zero live external API calls**:

```bash
# Run full test suite (store, DOM VM RBAC, mocked server endpoints, static guardrails)
bun test

# Run core business-logic & accounting unit suite
bun tests/store.test.js
```

### What the Test Suite Guarantees
- **Core Accounting & Store Logic**: Machine logs, Full Service bundles, Cafe/Side sales, atomic stock deduction, loyalty stamps, blind shift cash counts, and Day Close variance math.
- **DOM VM RBAC Tests**: Loads real HTML + `js/ui/shell.js` + view scripts inside a lightweight VM DOM harness to prove Attendants and Managers cannot access Admin-only tabs, DOM sections, or handlers.
- **Mocked Server Integration Tests**: Uses `Bun.spawn` + `--preload` fetch mocks and a temporary SQLite database to test every HTTP status code (`200`, `400`, `401`, `403`, `405`, `409`, `502`, `503`) without calling live Gemini, Google, or Telegram servers.
- **Static Guardrail Scans**:
  - Strict ES5 syntax check (`new Function(src)` + stripped-source ES6 regex) across all `js/**/*.js`.
  - Zero inline `on*=` HTML event handlers.
  - Zero duplicate element `id="..."` values in `index.html`.
  - Zero Unicode emojis in source/test files.
  - Monotonic version parity across `sw.js`, `AndroidManifest.xml`, and `build_apk.py`.

---

## 2. Release Version Pinning (PWA + Android Parity)

Whenever shipping a new version (for example `v4.9` -> `v5.0`), three version pins are bumped atomically in the Release Wave (`Wave 4`):

1. **PWA Service Worker (`sw.js`)**:
   - Bump `CACHE_NAME` (e.g., `'lvs-cache-v26'` -> `'lvs-cache-v27'`).
   - On next page load, the browser installs the new Service Worker, precaches fresh static assets, and purges old cache buckets on `activate`.
2. **Android Manifest (`android-app/src/main/AndroidManifest.xml`)**:
   - Bump `android:versionCode` by +1 (integer, e.g., `"21"` -> `"22"`).
   - Bump `android:versionName` (strict 2-part `"X.Y"`, e.g., `"4.9"` -> `"5.0"`).
3. **APK Build Script (`build_apk.py`)**:
   - Match `versionCode` and `versionName` identically to `AndroidManifest.xml` (enforced by automated tests).

---

## 3. Android APK Build & Keystore Verification

The shop's counter tablets run a bundled Android WebView APK (`LaundryPOS.apk`) that embeds all frontend files and adds native USB thermal printer support.

```bash
# 1. Build and sign LaundryPOS.apk from current HTML/CSS/JS assets
python build_apk.py

# 2. Verify APK signature certificate matches the shop's pinned keystore SHA-256
apksigner verify --print-certs LaundryPOS.apk
```

### Why Pinned Keystore Verification Matters
Android refuses to install an APK update over an existing installation if the signing certificate changes. Always verifying the SHA-256 digest guarantees counter tablets can self-update seamlessly from `/LaundryPOS.apk` without uninstalling or wiping local offline data.

---

## 4. Cloud Production Deployment (Docker + Railway)

The backend runs inside a minimal 5-line `Dockerfile`:

```dockerfile
FROM oven/bun:1
WORKDIR /app
COPY . .
EXPOSE 3000
CMD ["bun", "server/index.ts"]
```

### Required Production Environment Variables (Configured in Railway)

Never commit secrets to git. Configure them in **Railway -> Service -> Variables**:

| Variable | Purpose |
|---|---|
| `SYNC_SECRET` | Shared API key checked via `x-lvs-key` header on `/api/*` (server fails closed with `503` if unset) |
| `GEMINI_API_KEY` | Enables AI photo OCR for QR payment receipts and machine cycle counters |
| `TELEGRAM_BOT_TOKEN` | Sends automatic Day Close summaries to subscribed shop owners |
| `GOOGLE_CLIENT_ID` | *(v5.0+)* Google OAuth Web Client ID for pre-registered Admin & Manager Google Sign-In |
| `PORT` | Provided automatically by Railway (defaults to `3000` locally) |

### Persistent Storage
Mount a persistent Railway volume for the SQLite database (`server/sync.sqlite` or configured DB path) so multi-device sync state survives container rebuilds and redeployments.

### Clean Release Commit & Deploy Steps
1. Confirm `git diff --cached --name-only -- .sisyphus` is empty (never commit local agent plans, drafts, or evidence logs).
2. Stage only verified release files + rebuilt `LaundryPOS.apk`.
3. Commit with a clear, versioned message (e.g., `v4.9: Multi-bank and QRPh payment reference unification`).
4. Push to `main` — Railway automatically triggers a Docker build and zero-downtime deployment.
5. Watch deployment status until `SUCCESS` (via Railway dashboard or `railway_mcp`).

---

## 5. Post-Deploy Production Verification (`Wave 5: F1–F4`)

A release is **not considered shipped** until all four independent checks pass against `HEAD` and the live URL:

- **F1 (Plan Compliance)**: Every requirement and acceptance criterion in the approved plan is present in the shipped commit.
- **F2 (Code Quality & Security)**: Diff reviewed for auth bypasses, XSS escaping, ES5 safety, and fail-closed error handling.
- **F3 (Real Browser QA)**: Live production URL tested in a real browser at desktop and mobile (`390px`) viewports—checking UI rendering, zero console errors, active Service Worker cache version, and zero unintended mutations to live shop data.
- **F4 (Scope Fidelity)**: `git diff --name-only HEAD~1..HEAD` confirms only planned files were touched, `.sisyphus/` is absent from git history, and `git status` is clean.
