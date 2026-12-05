# VCFG to CFG converter

Use the Node.js and pnpm versions in `package.json` (`engines.node` and
`devEngines.packageManager.version`). `.agents/setup` installs this toolchain and
the frozen dependencies.

```bash
pnpm install --frozen-lockfile
pnpm check
pnpm lint
pnpm test
pnpm build
pnpm preview
```

TypeScript stays on stable 6.x: TypeScript 7 is outside the supported peer ranges
of `svelte-check` and `typescript-eslint`. All other direct dependencies use the
latest stable major available during this rollout.
