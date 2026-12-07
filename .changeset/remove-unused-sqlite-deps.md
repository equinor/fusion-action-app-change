---
"fusion-action-app-change": patch
---

Remove unused `sqlite` and `sqlite3` dependencies to resolve open `tar` security advisories.

- Remove unused `sqlite` and `sqlite3` direct dependencies from `package.json` and remove `sqlite3` from `allowBuilds` in `pnpm-workspace.yaml`
- Eliminate transitive `tar` (`7.5.22`) and `node-gyp` dependencies from `pnpm-lock.yaml`, resolving Dependabot alerts #130–#139 (and all 21 `pnpm audit` advisories) tracked in equinor/fusion-core-tasks#3349
- Externalize Node's built-in `string_decoder` module in `vite.config.ts` and rebuild `dist/index.js` so `@actions/exec` uses the built-in module rather than the removed transitive polyfill
