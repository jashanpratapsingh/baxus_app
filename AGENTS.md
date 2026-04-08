# AGENTS.md

## Cursor Cloud specific instructions

This is a single-package **Expo (SDK 53) React Native** application (BAXUS - a peer-to-peer rare spirits marketplace). It is frontend-only with no backend, database, or external service dependencies. All data is hardcoded/mock.

### Running the app

- **Dev server (web):** `npm run dev` starts the Expo dev server. Open `http://localhost:8081` in a browser. The first bundle takes ~7s; subsequent hot reloads are fast.
- **Build (web):** `npm run build:web` exports a static web build to `dist/`.
- **Lint:** `npm run lint` runs ESLint via Expo. On first run it auto-installs `eslint` and `eslint-config-expo` if missing, creating `eslint.config.js`.

### Caveats

- The `.npmrc` sets `legacy-peer-deps=true`, which is required for `npm install` to succeed.
- Expo prints version compatibility warnings on startup; these are cosmetic and do not block the dev server.
- The codebase has 4 pre-existing ESLint errors (unescaped entities) and 3 warnings (unused imports). These are in the original code and should not be treated as regressions.
