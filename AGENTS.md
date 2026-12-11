# CMS

Payload CMS 3, Next.js 16, React 19 and MongoDB. TypeScript source in `src/`. Canonical Payload/security rules: `docs/AGENTS.md`; read the relevant section before changes.

Tasks for repository cleanup: Beads in `dimamorar/agents` (`/home/node/work/agents`, prefix `ag-`), task `ag-nyo.7`; this checkout has no separate Beads database.

## Commands

Use pnpm 10.4.1 and the committed pnpm-lock.yaml. Node engine: `^22.23.4 || >=24.22.1`.

- `pnpm install --frozen-lockfile`
- `pnpm dev` (port 3001), `pnpm build`, `pnpm start`
- `pnpm lint`, `pnpm exec tsc --noEmit`
- `pnpm test:int` (Vitest), `pnpm test:e2e` (Playwright), `pnpm test` (both)
- `pnpm generate:types` after schema changes; `pnpm generate:importmap` after component changes.

## Environment and constraints

- Configure local environment from deployment documentation; never commit .env files or credentials. Removing a committed local env file does not erase its Git history.
- `docs/DEPLOYMENT.md` and `docs/DEPLOYMENT_QUICK_START.md`: MongoDB access, deployment and verification. `scripts/tunnel-mongodb.sh` opens the database tunnel; `scripts/deploy.sh` deploys remotely. Production/database operations require explicit authorization.
- Local API defaults to bypassing access control: pass `overrideAccess: false` when acting for a user. Pass `req` to nested hook operations for transaction safety, and use context flags to avoid hook recursion.
- Update generated types/import maps with the source change. Keep upload media and generated build/test artifacts out of Git.
- `docs/ARCHITECTURE.md`: architecture; `docs/REVALIDATION.md`: cache/revalidation behavior. Historical implementation notes do not override current code or approved requirements.
