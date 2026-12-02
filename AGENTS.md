# Edge Away

Away owns the interstitial page shown before a visitor leaves Umaxica. `src/index.ts`
builds the Hono app and `src/cloudflare.ts` is its Cloudflare Worker entry point.
Update the directory map in `README.md` when adding directories.

## Implementation boundaries

- Keep Jump's application, registry and signing material outside Away unless an Away decision
  records the change. Issue separate keys, key IDs, JWKS and rate-limit namespace IDs for Away.
- Document new required variables and put safe placeholders in `.env.example`. Keep real values
  out of source control.
- Follow strict TypeScript and the format and lint rules in `vite.config.ts`. Use descriptive
  filenames and implement only the current requirement.

## Verification and handoff

- Use the exact Node and pnpm versions in `package.json`. Run repository scripts through pnpm.
  Use `pnpm install --frozen-lockfile` in CI and `pnpm install` for intentional lockfile updates.
  Commit the updated `pnpm-lock.yaml`. Do not substitute npm, Yarn or Corepack.
- Put Vitest cases in `test/*.test.ts` and import test functions explicitly from `vite-plus/test`.
  Preserve the configured coverage thresholds. Put browser-visible HTTP behavior in
  `e2e/*.spec.ts` using the Playwright server in `e2e/server.ts`.
- Before handoff run `pnpm run format:check`, `pnpm run lint:check`, `pnpm run typecheck` and
  `pnpm run test:cov`. See the CI workflow for Worker and browser checks.
- Keep commits focused with imperative subjects. In a PR, give the purpose, related issues and
  checks performed or unavailable. Include screenshots for visible page changes.
