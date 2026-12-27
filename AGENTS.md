# tabs.chat · Working on the browser app

Use `main` as the integration branch. Start with the [README](README.md) and [development guide](docs/development.md). The app runs in the browser. Edit sources in `src/`. [build.js](build.js) regenerates the tracked standalone files in `dist/` and root `index.html`. The hosted build writes to ignored `dist-hosted/`. Check for existing changes before building. Keep generated files out of unrelated commits.

## First check and local development

From the repository root with Node.js 22.13+ (CI uses 24) and npm, run

```sh
npm run test:agents
```

Expect a check mark for agent settings and archive round trips and exit 0. This script uses built-in modules, fake storage and synthetic data. No install, credentials, browser or service is required.

- For builds and preview, review the lockfile and use `npm ci --ignore-scripts` in a clean copy. This replaces dependencies. With local startup authorized, `npm run dev -- --no-open` serves a temporary build on port 3000. Use a separate port if busy. Check the URL, edition and reload behavior. Stop only processes you started. Clean up your own temporary files even on failure.
- Use isolated browser profiles. Storage is per origin. Keys and [JSON backups](docs/user-guide.md#storage-and-backups) can contain readable secrets. Keep real profiles, transcripts, headers, presets and credentials out of builds, tests, console output and screenshots. Never inject real data with `--config`. Use synthetic provider and MCP fixtures. External calls, sharing links, paid services and uploads require authorization.
- For data changes use a synthetic older archive. Save, reopen and compare chats, attachments, notes, settings and ephemeral exclusions. Simulate quota errors. A successful return from `saveState` can hide omitted attachments. Before any real migration or recovery confirm permission, secure the original backup, prove restoration in isolation and preserve later writes.

## Checks by area

Run relevant checks during development and repeat quick checks on staged changes before commit. Inspect the diff, run `git diff --cached --check` and verify documentation content and links. These checks suffice for internal docs alone. For code, reproduce the behavior, keep a regression case and run relevant read-only static, unit and fast integration checks. Run the full applicable set if impact is unclear. Compare actual case counts and retain the first error. Failed, missing, skipped, cancelled, flaky or empty required tests block dependent steps until resolved.

- **Agent, provider or access changes** — Run the first check, `npm run test:reasoning`, `npm run test:providers` and `node scripts/test_connection_access.mjs`. Expect passing assertions. Test both direct and proxy behavior, denied access without side effects, errors, streaming and [shared links](docs/link-format.md) without credentials. Verify both ends of a changed contract.
- **UI and editions** — Follow [verification](docs/development.md#verification). Use `npm run test:dev` for preview. With a dedicated Chrome binary selected via `CHROME_PATH`, run `npm run test:ui` and `npm run test:resources`. Allow temporary local servers, profiles and generated files. Keep normal browser protections. Check persisted settings after reload, offline Normal and Lite, and local API fixtures. Use Playwright for all E2E tests. Migrate the current direct Chrome tests as you touch those paths and retain them until equivalent coverage is verified.
- **Distribution** — Run `npm run test:release` for the simulated redirect, then `npm run build`, `npm run build:hosted` and `npm run size` for both HTML editions, the hosted site and size limits. Check [dependencies](docs/dependencies.md), notices and vendor consistency. Updating vendors rewrites tracked assets.

## Push and merge constraints

[CI](.github/workflows/ci.yml) runs on pushes to `main`, pull requests, manual dispatch and workflow calls. A feature push alone does not start it. CI is optional before and after pushes and merges unless a project protection requires a check. Missing optional CI needs no waiver, PR or manual run. Investigate reported failures.

GitHub protects `main` with the strict **Build and test** check. Recheck branch protection and rules before merging or pushing. Before updating protected `main`, verify success on the exact candidate against the current base. The run triggered by that push comes too late. If needed, agree with Claudio on a manual run on a branch pointing to that SHA. If blocked, pause that step. Never bypass protections.

The check itself does not require a pull request. Open a PR only if Claudio asks or a technical rule requires one. In the latter case, explain the constraint and agree on opening it with Claudio first.

## Git for each maintainer repository

1. Before writing, name each repository and its purpose in chat. Announce newly discovered repositories before editing and confirm any scope extension. Read area instructions and check automatic effects. Keep read-only requests free of side effects.
2. Before development refresh remote references. Check base, branch, status, diff, staging, incoming and outgoing commits, other branches, worktrees and stashes. Preserve prior changes even within shared files. Clarify inseparable changes. Discarding work, rewriting history and cherry-picking require an explicit decision.
3. Resume existing work in its checkout. For new work use current `main`, fast-forwarding if only behind and safe. Preserve and report divergence or unexpected commits and propose reconciliation. Work directly on `main` or isolate the change on a feature branch. Prefer one active branch in the primary checkout. Agree on parallel writes with Claudio first, using separate branches and worktrees for independent work and one writer per shared file. Integrate one at a time and recheck the next against the updated base.
4. As soon as a logical unit is verifiable, review diff, staging and quick checks. Propose a commit containing only that unit and await Claudio's confirmation. Before independent work in the same repository, even on the same branch, make the approved commit or agree with Claudio on suspension and isolation. A new request grants no approval.
5. Recheck automatic effects before integration or push. If a push could deploy, stop before publishing and apply the release rules below. Present the result, diff, SHA if available, target, tests and limits. On `main` propose commit and direct push together. For a feature branch propose a direct merge into `main` without a PR. You may include push and cleanup in that proposal.
6. Wait for Claudio's approval of the named repositories and operations. Commit-only or merge-only approval leaves the result local. Then propose the push, destination and effects. If the base advances, check for interference and repeat affected tests. Obtain fresh approval if the reviewed result changes.
7. After merge inspect the resulting commit and diff. Repeat checks affected by conflicts or behavior changes. After every push verify the remote SHA. After pushing `main`, align the primary checkout with it if safe and idle, otherwise preserve it and explain what remains. Propose cleanup and remove only approved, fully integrated, unused local and remote feature branches and extra worktrees from this activity with no work to preserve.
8. On completion, interruption or handoff report each repository, branch, your changes and earlier ones, commit, push, merge, checks and remaining work. Propose the next step until closure.

## Choosing the release version (ADR-010)

Compare all changes since the component’s last release on the same line. Propose a `MAJOR.MINOR.PATCH` version and explain the highest impact, including in `0.x`. Use `PATCH` for compatible fixes and maintenance, `MINOR` for backward-compatible features and `MAJOR` for breaking changes or an explicitly agreed maturity milestone. Reset lower components to zero. Internal documentation changes outside the package need no version bump.

Keep the package and annotated tag aligned. Preserve the prerelease suffix when applicable and check the deployment target even for a beta.

## Pushing a version tag deploys the site

Check the [release workflow](.github/workflows/release.yml), [distribution guide](docs/deployment.md), account and targets. Every `v*` tag push triggers verification. Use an annotated `v<package.json version>` tag. A match can publish both standalone editions and SHA256SUMS to GitHub Releases and deploy the site to S3 and CloudFront, even for prereleases.

1. **Before creating or pushing the tag**, verify the exact integrated `main` commit, direct or merged. An unmerged branch requires Claudio's explicit exception for that branch and release. All other checks still apply.
2. Run the full regression on that commit before tagging. Use all [checks by area](#checks-by-area), including critical and affected flows, dedicated browser tests, both editions and hosted builds. A clean local copy suffices. Record SHA, commands or run links, environment and results. Reuse results only for the same SHA, components and configuration. Repeat on a changed candidate. Stop before tagging if any required regression result is missing or unsuccessful.
3. **Before triggering Release**, ensure it tests the exact package before installation, whether built by the tag or reused. Match commit, manifest, displayed version and digests. Stop on uncertain identity. Preserve published bytes and assign a new version to different content. Verify compatibility of old and new assets. The current [browser tests and build](.github/workflows/ci.yml#L49) use separate outputs. [Deployment](.github/workflows/release.yml#L64) extracts and uploads without a functional test of that archive. Stop before launching this path until it verifies the extracted site in isolation and installs only the tested files.
4. Git approval never authorizes release. Present the reviewable result, evidence, effects and limits to Claudio. Obtain separate explicit production approval for the version, destination and operation before tagging, publishing or deploying.
5. Verify the run and delivery receipt, published files and digests, live version and JS, canonical site, exact www redirect and a safe authorized functional check. A generic page match alone is insufficient. Report partial releases by destination. Before retrying, compare the receipt with actual state and repeat only the failed safe check if already live. A new deployment or rollback requires fresh approval and a compatible tested version through the release path.

Infrastructure changes need separate approval. `npm run deploy:aws` builds locally, modifies CloudFormation and [uploads files](deploy/upload.sh), potentially deleting objects and invalidating caches. Direct upload instructions in the guide describe technical effects. Use the approved tag workflow for releases.

## Maintainer records

- [ADR-GAPS.md](ADR-GAPS.md) is optional during development. When resolving a known gap, verify and update it in the same change, retaining remaining issues. [ADR-CRITICAL-TASKS.md](ADR-CRITICAL-TASKS.md) lists proposals. Only the maintainer assigns work.
- For shared decisions in the maintainer environment, use LogsMe via MCP. Find the project and subject with `search_notes`, confirm location with `get_note_context` and read relevant notes with `get_note`. Separate proposals from approved decisions. When an agent is addressed by name, use `load_agent` and clarify only ambiguous matches. Keep the role until explicitly changed. For a specific task call `load_mission` with `task_id`, adding `include_agent: false` only if a role is already selected. Assignments and snapshots do not change that role. Ordinary development needs no task.
- Follow the selected instructions and explicit embeds within higher-level rules and actual permissions. Read only relevant skill notes or `SKILL.md` via `read_attachment`, verifying version and hash. Report missing sources and pause only dependent work. Keep operational decisions in the repository. For an assigned LogsMe task use `get_task` to check status and active runs before resuming. Deliver results, checks and limits via `add_task_comment` and update status with `task_command` only within the assignment. Do not send external messages without authorization.
