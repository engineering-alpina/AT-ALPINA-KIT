# DEPLOY

This repo is a shared library kit, not a service. Nothing is deployed to a server. "Release" means cutting a git tag that consumers pin.

## Target
- Git tags on GitHub `engineering-alpina/AT-ALPINA-KIT` (private). No npm registry, no server.
- Packages: `@alpina/service-kit`, `@alpina/auth`, `@alpina/contracts`, `@alpina/ui`. All share one version.
- Latest tag at verification: `v0.4.4`. Per CLAUDE.md, AT-ALPINA-HUB consumes `v0.4.3`.

## URL
- None. Repo: https://github.com/engineering-alpina/AT-ALPINA-KIT

## Build/Release
- Node >= 22, pnpm 11.5.2. `pnpm build`, `pnpm test`, `pnpm typecheck`, `pnpm lint`.
- Release: `pnpm release <major.minor.patch>` (`scripts/release.mjs`). It refuses on a dirty tree or an existing tag, refuses if a kit package lists another kit package in `dependencies`, runs typecheck, test and build, bumps every package version, commits `chore(release): vX.Y.Z` and creates an annotated tag.
- Then push by hand: `git push origin main vX.Y.Z`. Tags are never moved; fix forward with a new patch.
- Each package builds to `dist` through its `prepare` script when a consumer installs it.

## Deploy trigger
- Manual. No CI workflow in this repo (no `.github/`).

## Env
- None at build or release time. Runtime variable names belong to each consuming service.

## Consuming (pinning)
- Consumers pin every kit package they use at one tag via a git URL, for example
  `"@alpina/auth": "github:engineering-alpina/AT-ALPINA-KIT#v0.4.4&path:/packages/auth"`, or the equivalent `git+https://github.com/engineering-alpina/AT-ALPINA-KIT.git#v0.4.4&path:/packages/auth`.
- The consumer's `pnpm-workspace.yaml` must allow the build (`allowBuilds`) for each kit package, or install fails with `ERR_PNPM_GIT_DEP_PREPARE_NOT_ALLOWED`.
- Bump a consumer by changing the tag in all its kit URLs at once, then reinstall.
- Note: `scripts/release.mjs` prints the old repo name `alpina-kit` in its example URLs. Verify the URL resolves before copying it.

## Auth
- Installing needs read access to the private GitHub repo (https via the `gh` credential helper or a token in CI).

## Backup/Monitoring
- None documented. Git history on GitHub is the only copy besides local clones.

## Last verified
2026-12-07 (tags, versions and release script read from the repo; no consumer install was run).
