# Lumen

## Where to edit and what to run

Run from the repo root. Combine matching rows and always run `git diff --check`.

| Change                                                 | Checks                                      |
| ------------------------------------------------------ | ------------------------------------------- |
| `src/` components, composables or public types         | Format, Types, Build, Pack                  |
| CSS, including `src/style/`                            | Format, Build, Pack                         |
| `docs/`, VitePress or Cloudflare config                | Format, Build                               |
| Declarations: `src/scripts/generate-dts.cjs`           | Regenerate, then check as public types      |
| Dependencies, exports, package files or release config | Frozen install, Format, Types, Build, Pack  |
| Build, CI or tooling behavior                          | Regression tests and all affected checks    |
| Only `AGENTS.md`                                       | Verify paths, commands and single-file diff |

- **Frozen install:** `pnpm install --frozen-lockfile` with the pinned tools.
- **Format:** `pnpm run format:check` runs Biome (format, lint, imports). `pnpm run format` writes fixes.
- **Types:** `pnpm -C src exec tsc --noEmit -p tsconfig.json` checks source TS, not all Vue templates.
- **Pack:** `npm_config_cache=/tmp/lumen-npm-cache npm pack --dry-run --json ./src`. Review the full file list.
- **Build:** `pnpm run build` calls `pnpm -F=docs build` (`vitepress build`). This tests integration, not
  Format, Types or Pack. Include Build for relevant tooling changes. There is no separate test suite.
  For a standalone Lumen build on the shared host, run this instead:
  `flock -w 60 -E 75 /tmp/workspace-content-build-0902.lock pnpm run build`.
  Exit 75 means contention. Retry within task limits; never bypass the lock or kill its holder.

## Before editing

- Check cwd, origin, branch/upstream, head/base, ahead/behind, worktree, index, untracked files, stashes
  and active Git operations once. If clean and behind the intended upstream, run `git pull --ff-only`.
  Report divergence or unfamiliar edits. Never stash, reset, clean or overwrite existing work.
- Read the relevant code and config. Preserve pins; avoid unrelated refreshes and speculative safeguards.
  Use `.nvmrc` and root `package.json` for Node and pnpm, manifests and `pnpm-workspace.yaml` for constraints,
  `pnpm-lock.yaml` for resolutions and config schemas for tool versions. Keep version snapshots out of this guide.
- Reuse installed tools and dependencies or run a frozen install if needed. For approved dependency edits,
  use pnpm and update the lockfile. Never validate with `pnpm clean` or its subtasks: they can delete it.
- Verify pinned pnpm behavior before changing `minimumReleaseAge: 0`. Reserve `allowBuilds` for installed
  packages with lifecycle scripts. Keep registry credentials outside the repo; leave `.npmrc` absent.

## Library

- `@theojs/lumen` ships unbundled TS, Vue, CSS and declarations as ESM. `src/components/index.ts` exports
  public components; `src/components/common/` is internal. Composables, types and styles are public.
- Preserve names, props, CSS variables, paths and `src/package.json` contracts (`exports`, `files`, `sideEffects`)
  unless breaking changes are explicitly approved. Root `readme.md` is a symlink to `src/readme.md`.
- Keep the `components-var.css` and `iconify-icon` side-effect imports in `src/types/index.ts`.
- Declare runtime keys inline in `defineProps`. Importing value types is fine, but using
  `defineProps<ImportedInterface>()` can break Vue SFC compilation. Verify with Build.

## Docs site

- VitePress uses `workspace:*` to exercise the root export, styles, components, analytics and public types.
  `pnpm run dev` and `pnpm run preview` only serve the site.
- Use absolute links like `/guide/getting-started` in `docs/.vitepress/configs/sidebar.ts`.
  The LLM plugin can miss pages when a section `base` is paired with relative links.

## Generated files

- Edit sources, not output. Build copies `docs/public/` into `docs/.vitepress/dist/` and emits
  `llms.txt` and `llms-full.txt`. Cloudflare redirects `/llms.md` and `/llms-full.md` to them.
- Run `pnpm run generate:dts` for generator or output changes and before every release. Review `index.d.ts`,
  `shims.d.ts` and `style.d.ts` in `src/types/`. Commit any resulting diffs before release.

## Delivery and releases

- Validate the final candidate once. Reuse results only if head/base, diff, pins, lockfile, config, toolchain
  and relevant environment match. Inspect affected artifacts separately. Report failures and rerun invalidated
  checks only. Keep logs and tools outside build caches. Do not rebuild unchanged inputs after delivery.
- Get Theo's explicit approval to commit, push, modify PRs, merge, publish, deploy or delete branches.
  Recheck the remote and candidate. Stage only reviewed paths, push normally and verify the remote SHA and CI.
  Report Git state, warnings, blockers and which checks passed, failed or remain pending.
- `.github/workflows/cr.yml` previews `src/**` via `pkg-pr-new`. Neither it nor the scheduled npm download report
  validates changes. CodeQL default setup, SonarCloud and Cloudflare Pages are external integrations.
  Pages runs `pnpm run build` on `s-theo/lumen` main and publishes `docs/.vitepress/dist/`.
- Run `pnpm run release` only with Theo's release approval. It uses bumpp to sign and push the commit and tag.
  The `v*` workflow publishes `src/` to npm via trusted publishing and creates GitHub release notes.
