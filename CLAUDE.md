# Claude Code Instructions for tyalau.github.io

My personal website: Next.js (App Router, static export to GitHub Pages), React 19, TypeScript, Material UI, content from Sanity and the GitHub API. It is a **private app, not a published package**. It deploys on every merge to `main`. Required Node and pnpm versions live in `engines` and `packageManager` in `package.json`; do not copy version numbers elsewhere.

Context is layered. This file holds what applies everywhere. Path-scoped rules in `.claude/rules/` load when you read a matching file.

## Shared setup lives in other repos

- **Lint, format and TypeScript config** come from `@tyalau/eslint-config`, `@tyalau/prettier-config` and `@tyalau/typescript-config`, published from [engineering-hub](https://github.com/tyalau/engineering-hub). Do not copy their rules into this repo. If a rule is wrong, change the preset there.
- **CI building blocks** (`triage`, the `setup` action, the Claude workflows) come from [tyalau/.github](https://github.com/tyalau/.github) at `@main`. Edit them there, not here.
- **Claude rules and skills** in `.claude/rules/` and `.claude/skills/` are synced from `tyalau/.github` with `pnpm sync:claude`. Do not edit them here; put repo-specific guidance in this file. This site has no changesets and no tests, so the synced `changeset` skill and `testing` rule do not apply.

## Project structure

- `src/app` holds the routes, `src/containers` the page sections (`Profile`, `Repos`), `src/components` shared UI, `src/hooks` hooks and `src/sanity` the Sanity client. Use the `@/` alias.
- The site is a static export (`output: 'export'`). Everything is fetched at **build time**: no runtime server, no API routes, no per-request data.
- `Repos` is a server component that calls the GitHub API during the build.

## Environment and secrets

- `NEXT_PUBLIC_*` values (Sanity project ID and dataset) are bundled into client JavaScript. Treat them as public.
- `REPOS_GITHUB_TOKEN` is read at build time only. Never give a token a `NEXT_PUBLIC_` prefix and never read it in a client component.
- Local development needs `.env` (copy `.env.example`). CI reads the same names from Actions secrets and variables, and from the Dependabot secrets store for Dependabot PRs.

## Workflow

### Commands

`pnpm dev`, `build`, `lint`, `check-types`, `format`, `format:check`, `sync:claude`.

### Definition of Done

A change is done only when all of these hold:

1. `pnpm lint` passes with zero warnings.
2. `pnpm check-types` passes.
3. `pnpm format:check` passes.
4. `pnpm build` succeeds.
5. No private credential reaches client code (see Environment and secrets).

Pre-commit hooks (Husky) run Prettier on staged files and validate commit messages. Do not bypass them with `--no-verify`.

### Dependencies

Dependabot opens PRs quarterly, with minor and patch updates grouped. Packages that must move together are bumped in the same PR (`next` with `eslint-config-next`). When a `@tyalau/*` preset is bumped, read its release notes: new lint rules can fail `pnpm lint`.

### Commits and pull requests

- Commits follow Conventional Commits. The message explains the **why**, not just the what.
- Keep the subject to 72 characters or fewer. Add a body only when the why isn't obvious from the subject: 2 to 4 sentences, no bullet lists restating the diff.
- PRs use the template (`Summary` and optional `Notes`). CI must pass before requesting review.
- Branch names start with `feat/`, `fix/`, `docs/`, `refactor/`, `chore/` or `ci/`; the shared labeler reads them.

## Accessibility

`jsx-a11y` is enabled in the shared ESLint config. Fix violations; do not suppress them.
