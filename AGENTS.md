# Agent Instructions

## Project at a glance

Countdown Timer is an Obsidian plugin (desktop and mobile, `isDesktopOnly: false`) that renders a ticking countdown for every ```` ```countdown ```` code block. The block body is YAML (`title`, `target` or `duration`, optional `format`) written by whoever can edit the note, and vaults are often synced or shared, so treat that text as untrusted input. The plugin makes no network requests, holds no credentials and persists no data; keep it that way unless a change is deliberately reviewed. See [Security-sensitive changes](#security-sensitive-changes).

- Stack: TypeScript (strict), esbuild, Jest with `ts-jest` (node environment), ESLint (with `eslint-plugin-obsidianmd`) and Prettier. `.nvmrc` pins the Node version and CI reads the same file. `.npmrc` sets `ignore-scripts=true`, so install scripts never run.
- Layout: `src/main.ts` (plugin entry point), `src/types.ts`, `src/parsers` (YAML config, duration and date/time parsing), `src/formatters` (strftime-style display formatting), `src/components` (timer renderer and settings tab). Tests in `tests/` mirror `src/`.
- Tests use fake values and the `obsidian` stub in `tests/__mocks__/obsidian.ts`. Never depend on a real vault or on the real clock; use Jest fake timers.
- Follow `CONTRIBUTING.md`: changes are test-driven (write the failing test first), and parsers return `valid: true/false` discriminated unions rather than throwing.
- The only runtime dependency bundled into `main.js` is `js-yaml`; `obsidian` is external (provided by the host). Everything else is build, lint or test tooling.

## Branches, commits and pull requests

- The default branch is `master`. Open pull requests against `master`.
- Do all work on a feature branch, never directly on `master`.
- Write a short, imperative, present-tense sentence as the commit message and PR title, under 72 characters, matching the existing history (for example `Add Target Date/Time Display to Timer`). Version bumps are committed as `chore: update version to X.Y.Z`. Dependabot upgrades keep Dependabot's own title (`Bump <package> from A to B`). PRs are squash-merged and the title ends in `(#NN)`.
- Every PR description includes one line on the threat model: `Threat model: no impact` or `Threat model: updated (IDs)`. See [Security](#security-sensitive-changes).
- Every PR includes the version bump described below, unless it only touches installation or release scripts, CI pipeline definitions, or `AGENTS.md`.

## Versioning

This plugin follows [Semantic Versioning](https://semver.org/). Every pull request that changes the plugin must bump the version, with these exceptions:

- Changes that only touch installation or release scripts (`scripts/install.*`, `scripts/uninstall.*`, `scripts/release.sh`).
- Changes that only touch CI pipeline definitions (`.github/workflows/`) or `.github/dependabot.yml`.
- Changes that only touch `AGENTS.md`. It does not ship in the release and does not affect users.

Documentation-only changes elsewhere (README, CONTRIBUTING, the threat model), source changes, test changes, style changes, and dependency changes all require a bump.

### Choosing the bump level

| Level | When to use | Examples |
| --- | --- | --- |
| **major** | Major releases, especially backwards-incompatible changes. | Removing or renaming a code-block key or format code so existing blocks stop working, changing the meaning of an existing block, raising `minAppVersion` in a way that drops support for older Obsidian versions, dropping mobile support. |
| **minor** | New features or functionality changes. | A new config key, a new date or duration syntax, a new format code, a new setting, a change to how an existing timer behaves or looks. |
| **patch** | Dependency upgrades, and bug fixes that do not change behavior. | Bumping `prettier` or `jest`, fixing a crash or display glitch, refactors with no user-visible change. |

If a PR mixes kinds of change, use the highest level that applies. When unsure between two levels, pick the higher one.

### Files that carry the version

The version lives in four files, and they must always agree:

- `package.json`
- `package-lock.json` (both the top-level `version` and `packages[""].version`)
- `manifest.json` (this is what Obsidian reads, and what the release workflow publishes)
- `versions.json` (maps plugin version to minimum Obsidian version; `version-bump.mjs` adds an entry for the new version, using the current `minAppVersion`)

Do not edit these by hand. Use the steps below so they stay in sync.

### Procedure

1. Decide the level (`major`, `minor` or `patch`) using the table above.
2. Run the three steps from the repository root:

   ```bash
   npm version <major|minor|patch> --no-git-tag-version
   node version-bump.mjs
   npm install
   ```

   `npm version` updates `package.json`, `version-bump.mjs` copies the new version into `manifest.json` and `versions.json`, and `npm install` syncs `package-lock.json`.

   `npm run release -- <major|minor|patch>` (`scripts/release.sh`) runs the same steps and then creates a commit itself (`chore: update version to X.Y.Z`). Prefer the manual steps above when the commit message must follow other conventions (for example, attribution lines), or when the version bump should be part of an existing commit.
3. Check `git diff`: only version lines should change in `package.json`, `package-lock.json` and `manifest.json`, plus one new line in `versions.json`. If `npm install` changed dependency versions, revert those changes.

   Use the Node version in `.nvmrc` (and the npm that ships with it) so the lockfile is written the way CI expects. An older npm rewrites the lockfile differently and can crash on some dependency changes. As a last resort, restore `package-lock.json` from `master` and edit only its two version lines.
4. Commit the bump on the PR branch, either in the feature commit or as a separate `chore: update version to X.Y.Z` commit.
5. Do not create git tags or GitHub releases by hand.

### Dependabot pull requests

Dependabot opens weekly npm and GitHub Actions upgrade PRs (`.github/dependabot.yml`). Do not merge them unbumped and follow up with a separate "update version" PR or commit afterwards. The version bump belongs with the upgrade, so the upgrade and its release go out together.

- **npm dependency upgrades** (`package.json` / `package-lock.json`, including dev dependencies and lockfile-only transitive bumps) are a **patch** bump, per the rules above. Add the bump before the PR is merged.
- **GitHub Actions upgrades** only change `.github/workflows/`, which is exempt from versioning. Do not bump them.
- If an upgrade changes the plugin's behavior (for example, a new `js-yaml` major changes how a code block is parsed), treat it as the level that behavior change deserves (usually **minor**, or **major** if existing blocks break) rather than patch, and say why in the PR.

To add the bump to a Dependabot PR:

1. Check out the Dependabot branch (`dependabot/npm_and_yarn/...`) and make sure it is up to date with `master` by **merging** `master` into it. Never rebase, amend or force-push it.
2. Run the [procedure](#procedure) above with `patch`. `npm install` must not change any dependency versions beyond what Dependabot already changed; if it does, revert that part of the diff.
3. Commit with `chore: update version to X.Y.Z` and push to the same branch. Pushing to a Dependabot branch makes Dependabot stop updating it itself; if it later needs a refresh, merge `master` in manually, or comment `@dependabot recreate` and redo the bump on the new branch.
4. If you cannot push to the Dependabot branch, open your own PR with the same upgrade plus the bump, say `Supersedes #NN` in the description, and close the Dependabot PR once yours is merged.
5. PRs are squash-merged (linear history, titles ending in `(#NN)`), so extra commits collapse into one commit on `master`. Keep Dependabot's title (for example `Bump globals from 17.3.0 to 17.14.0 (#40)`) so the squashed commit describes the dependency change, not the bump.

Several PRs open at the same time (Dependabot or not) will conflict on the version lines in `package.json`, `package-lock.json` and `manifest.json` as each one merges, and on `versions.json`. When that happens, merge `master` into the branch, resolve the conflict by taking `master`'s version, and re-run the procedure so the bump is applied on top of the newest version. Never hand-pick a version number to resolve it.

### Releases

The `Release` workflow (`.github/workflows/release.yml`) runs when `manifest.json` changes on `master`. It builds the plugin and creates a GitHub release named after the `manifest.json` version, attaching `main.js`, `manifest.json` and `styles.css` from `dist/`, and skipping the step if that release already exists. Merging a PR with a version bump therefore publishes a release, so make sure the bump is correct before merge, and bump once per PR rather than once per commit.

## Handling Dependabot pull requests

Agents asked to process Dependabot PRs have the autonomy to **merge them without asking for further approval** once every condition below is met. Human supervision is only needed when a change is backwards incompatible or needs a human-driven decision; see [When to stop and ask](#when-to-stop-and-ask).

### Conditions for merging on your own

Merge a Dependabot PR (squash, as for every PR here) only when **all** of these are true:

1. The upgrade is backwards compatible and needs no decision from a person (see below).
2. The version bump is in the PR (see [Dependabot pull requests](#dependabot-pull-requests) under Versioning). GitHub Actions upgrades that only touch `.github/workflows/` are exempt.
3. The checks in [Checks before pushing](#checks-before-pushing) pass locally from a clean install (`rm -rf node_modules && npm ci`).
4. **Every** CI check is green on the PR's current head commit: `Lint`, `Format`, `Typecheck`, `Test` and `Build`, plus any code scanning (CodeQL) checks the repository has enabled. Never merge on pending or red checks, and never skip, disable or loosen a test or check to get green.
5. The PR is mergeable (no conflicts) and has no unresolved review comments.

### Working through several PRs

- Take them **one at a time**, lowest risk first (lockfile-only transitive bumps and patch/minor dev dependencies, then `js-yaml` and other runtime-adjacent changes, then anything larger). Every merge changes `master` and its version, so the next PR needs `master` merged into it and a fresh bump (the next patch version) on top. Do not open several in parallel.
- For each PR: check out its Dependabot branch, merge `origin/master` into it (never rebase, amend or force-push), run `npm ci`, apply the patch bump, run the local checks, commit `chore: update version to X.Y.Z`, push to the same branch, wait for CI, then merge.
- Squash-merge with Dependabot's title ending in the PR number, for example `Bump globals from 17.3.0 to 17.14.0 (#40)`. Do not use the version bump as the title.
- Each merge changes `manifest.json` on `master`, so the Release workflow publishes a release per merged PR. That is expected.
- Afterwards, report what was merged (and anything that was not, with the reason).

### Things that go wrong, and what to do

- **Dependabot rewrote its branch.** When `master` moves, Dependabot rebases and force-pushes its branch, so your push is rejected as non-fast-forward. Do not force-push, and do not merge the old history. Fetch the branch, reset your local copy of it to the new remote branch (your unpushed commits are the only thing you discard), and re-apply the version bump and any extra changes on top.
- **Packages that must move together.** Some packages are pinned to each other through peer dependencies: `typescript` with `typescript-eslint` and `ts-jest`; `jest` with `@types/jest` and `ts-jest`; `@eslint/js` with `eslint` and `typescript-eslint` / `eslint-plugin-obsidianmd`; `@types/node` with the Node version in `.nvmrc`; `js-yaml` with `@types/js-yaml`. When `npm ci` fails with an `ERESOLVE` peer dependency conflict, check whether a partner has to move in the same PR rather than leaving CI red. A version-locked pair moving together is not a reason to stop, but a partner that does not support the new version yet is (see below).
- **npm crashes while resolving** (`Cannot read properties of null (reading 'edgesOut')`). That is a bug in older npm versions. Use the Node version from `.nvmrc`, starting from `master`'s `package.json` and `package-lock.json` if Dependabot's lockfile is inconsistent, then confirm with a clean `npm ci`. Do not delete the lockfile and regenerate it from scratch, which drifts unrelated packages.
- **Lockfile noise.** Dependabot's lockfile can differ from `master`'s in ways that are not version changes (optional peer entries, the `obsidian` range). That is fine. Do compare which packages changed versions: only the upgraded package, its version-locked partners and their own transitive dependencies should move.
- **Red CI that is not the upgrade's fault.** Show it is red on `master` too, or fix the root cause. Re-run a job at most once. Do not merge around it.
- **A non-Dependabot PR with a pending bump is open.** Whichever PR merges second must merge `master` in and re-apply its bump. Do not merge a Dependabot PR on top of someone's in-flight bump without re-running the procedure.

### When to stop and ask

Leave the PR open and ask the repository owner when any of these apply:

- **Backwards incompatible.** A major version upgrade that has breaking changes, an upgrade that needs source or configuration changes to keep the plugin working or behaving the same (for example an ESLint or TypeScript major that needs config or code changes, or a new `js-yaml` major that changes how blocks parse), an upgrade that changes what users see, or one that would raise `minAppVersion` or drop support for an Obsidian version the plugin still supports.
- **A human decision is needed.** More than one reasonable way to resolve a conflict, a dependency that is deprecated, abandoned or has changed owner, a license change, a choice between upgrading and pinning or replacing a package, or a peer partner (for example `typescript-eslint` or `ts-jest`) that does not yet support the new version.
- **Security-sensitive.** Anything covered by [Security-sensitive changes](#security-sensitive-changes), including a new dependency with install scripts or native code, any change to `js-yaml` or another dependency bundled into `main.js`, and any change to `.github/workflows/`, `esbuild.config.mjs`, `version-bump.mjs` or `scripts/` beyond the upgrade itself.
- **You cannot get it green** without changing behavior, tests or configuration in a way you are not sure is right.

Say what you found and what the options are. Do not merge in the meantime.

## Checks before pushing

CI (`.github/workflows/ci.yml`) runs the following on every PR, as five separate jobs, and all must pass. Run them locally first (`npm ci`, or `npm install` if `node_modules/` is missing):

```bash
npm run lint
npm run format:check
npm run typecheck
npm run test
npm run build
```

`npm run build` also runs the typecheck before bundling. Use `npm run format` to fix Prettier failures. There is no coverage threshold. Do not commit build output (`dist/`) or coverage output (`coverage/`); both are gitignored.

CI runs the tests in the runner's default timezone only. Target dates and the times shown depend on the local timezone, so when a change touches dates, times, or anything derived from `new Date()`, also run the tests in two non-UTC zones locally:

```bash
TZ=America/Los_Angeles npm test
TZ=Pacific/Auckland npm test
```

Add or update tests alongside the change, written first. A change to a parser needs both valid and hostile-input cases in `tests/parsers/` (aliases, huge or non-finite values, unknown and prototype-polluting keys), and a change to the renderer needs coverage in `tests/components/`.

## Documentation to keep in sync

Update the docs in the same PR as the code change:

- `docs/security/threat-model.md`: update it when the change matches the table in section 1.1 ("When you MUST update it"): changes to how a block is parsed, new sinks that render config text as markup, new network calls, new persisted data, new timers or listeners, CI/release/build or script changes, new runtime dependencies or a `js-yaml` upgrade, and relaxing a control in section 6. Update section 5.4 (dependency posture) when the dependency picture changes materially, and add a row to the review log (section 11) when you change a threat, control or invariant.
- `README.md`: update the feature list, config keys, format codes and examples when user-facing behavior or settings change. The settings tab help text in `src/components/settings-tab.ts` must stay consistent with it.
- `CONTRIBUTING.md`: update the commands, project structure and release steps when they change.

## Security-sensitive changes

- Never open a public issue, PR, comment or commit message that describes a suspected vulnerability. The repository has no `SECURITY.md`; report it privately through GitHub's "Report a vulnerability" form (the repository's Security tab) or directly to the maintainer.
- Read `docs/security/threat-model.md` before changing anything that touches parsing of block content, rendering, network calls, persisted data, or the build and release pipeline. Check the change against the invariants in section 7 and the controls in section 6.
- Treat these as needing explicit human review, and call them out in the PR description:
  - how a code block is parsed: `yaml.load` and its schema (currently `JSON_SCHEMA`), `src/parsers/`, new config keys, new date or duration syntax, and anything that reads more than the documented keys;
  - rendering config text as markup (`innerHTML`, `MarkdownRenderer`, `createEl` with HTML, a `Notice` built from a `DocumentFragment`) or building a URL from note content. Config-derived text must reach the DOM only through `setText` / `text:`;
  - any new outbound network request, remote asset, or runtime dependency, and any upgrade of `js-yaml` or another dependency bundled into `main.js`;
  - new data written to disk or the vault (`loadData` / `saveData`, edits to notes);
  - new timers, intervals or event listeners (they must be stopped when the block is discarded or the plugin unloads);
  - changes to `.github/workflows/`, `esbuild.config.mjs`, `version-bump.mjs`, `.npmrc`, `scripts/` (including how `manifest.json`'s `id` is used by the install and uninstall scripts), or `manifest.json` fields other than `version`.
- Never put note content in logs or `Notice`s beyond what the user typed into the block being rendered.
- Never commit secrets, tokens or real personal data. Tests must use fake values.
- Do not relax a control listed in section 6 of the threat model without recording it in sections 6 and 7 of that document.
