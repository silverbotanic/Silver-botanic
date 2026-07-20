# Silver-Botanic

Static marketing site for Silver Botanic Nursery, built with **Gatsby v2** (React 16). No backend, database, auth, or external services. Content lives in `src/pages/` and `src/components/`.

## Cursor Cloud specific instructions

### Node version (important)
Gatsby v2 and its native deps (`sharp@0.21`) do **not** work on modern Node. This project requires **Node 10** (`v10.24.1`, installed via nvm). Node 14+ fails: `sharp@0.21`'s C++ addon uses `v8::Handle` (removed in Node 12+) and has no prebuilt binary for Node 14. Node 10 fetches a prebuilt `sharp` binary, avoiding native compilation entirely.

- The update script installs/uses Node 10 and runs `npm install`.
- Interactive shells default to Node 10 (nvm `default` alias + `~/.bashrc` sources nvm).
- Non-interactive shells (e.g. one-off tool commands) may resolve a newer system Node from `/exec-daemon` first. Before running any `npm`/`gatsby` command in such a shell, select Node 10 explicitly:
  `export PATH="$HOME/.nvm/versions/node/v10.24.1/bin:$PATH"` (or `nvm use 10`).

### Running the site
Dev server: `npm run develop` (alias `npm start`) → serves at `http://localhost:8000/` (GraphiQL at `/___graphql`, webpack HMR socket on `8001`). Gatsby renders content client-side in dev, so `curl` of `/` returns the app shell without the page text; verify in a browser.

Production preview: `npm run build` then `npx gatsby serve` (port `9000`).

### Lint / format / test
- No dedicated lint script; `gatsby develop`/`build` run ESLint and print warnings inline (e.g. unused `Link` import) — these are warnings, not errors.
- Format: `npm run format` (Prettier over `src/**/*.js`).
- No automated tests are configured; `npm test` intentionally exits with an error.
