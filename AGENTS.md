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

Before commit, inspect staged content, run `git diff --cached --check` and check documentation links. For code, reproduce the behavior, keep a regression case and run relevant static, unit and fast integration checks. Run the full applicable set if impact is unclear. Compare actual case counts and retain the first error. Missing, skipped, flaky or empty results leave dependent checks open.

- **Agent, provider or access changes** — Run the first check, `npm run test:reasoning`, `npm run test:providers` and `node scripts/test_connection_access.mjs`. Expect passing assertions. Test both direct and proxy behavior, denied access without side effects, errors, streaming and [shared links](docs/link-format.md) without credentials. Verify both ends of a changed contract.
- **UI and editions** — Follow [verification](docs/development.md#verification). Use `npm run test:dev` for preview. With a dedicated Chrome binary selected via `CHROME_PATH`, run `npm run test:ui` and `npm run test:resources`. Allow temporary local servers, profiles and generated files. Keep normal browser protections. Check persisted settings after reload, offline Normal and Lite, and local API fixtures. Current tests use Chrome directly. Use Playwright for E2E coverage going forward.
- **Distribution** — Run `npm run test:release` for the simulated redirect, then `npm run build`, `npm run build:hosted` and `npm run size` for both HTML editions, the hosted site and size limits. Check [dependencies](docs/dependencies.md), notices and vendor consistency. Updating vendors rewrites tracked assets.

[CI](.github/workflows/ci.yml) runs on pushes to `main`, pull requests, manual dispatch and workflow calls. A feature push alone does not start it. Arrange an authorized run on the proposed SHA or agree on equivalent checks before and after integration.

## Git for each maintainer repository

1. Before writing, name each repository and its purpose in chat. Announce newly discovered repositories before editing and confirm any scope extension. Read area instructions. Keep read-only requests free of side effects.
2. Before development refresh remote references. Check base, branch, status, diff, staging, incoming and outgoing commits, other branches, worktrees and stashes. Preserve prior changes even within shared files. Clarify inseparable changes. Discarding work, rewriting history and cherry-picking require an explicit decision.
3. Resume existing work in its checkout. For new work fast-forward the base and create a feature branch before editing. Report divergence or unexpected commits. Prefer one active branch. Agree on any parallel writes first, using separate branches and worktrees for independent work and one writer per shared file. Integrate one at a time.
4. As soon as a logical unit can be verified, review diff, staging and quick checks. Propose a commit containing only that unit and await confirmation. Before any independent work in the same repository, even on the same branch, make the approved commit or agree on suspension and isolation. A new request grants no approval.
5. On completion, interruption or handoff report each repository, branch, your changes and earlier ones, commit, push, merge, checks and remaining work. Propose the next step until closure. Each approval covers only the named repositories and operations. After commit-only approval keep the commit local and propose the push, destination and effects.
6. Present the result, diff, SHA, target, tests and limits. Verify CI on the proposed SHA or obtain a specific exception with equivalent checks before and after. Propose direct merge without a PR and wait for approval. Respect protections. Recheck if the base advances and seek fresh approval if the result changes.
7. Propose push and cleanup explicitly. Verify the remote SHA after every approved push. After pushing the integrated branch recheck CI or the agreed equivalent and align the primary checkout if safe and idle. Remove only approved, fully integrated, unused branches and extra worktrees from this activity with no work to preserve.
8. Merge approval excludes release. Obtain separate maintainer confirmation for the version, destination and operation before tagging, publishing, deploying or rolling back. Use a verified integrated commit. A feature branch release requires an explicit exception for that branch and release. Existing controls still apply.

## Pushing a version tag deploys the site

1. Check the [release workflow](.github/workflows/release.yml) and [distribution guide](docs/deployment.md). Every `v*` tag triggers verification. A matching annotated `v<package.json version>` can publish both standalone editions and SHA256SUMS to GitHub Releases and deploy the tested hosted artifact to S3 and CloudFront, even for prereleases. Confirm integrated SHA, regression, account, target, effects and explicit production approval before tagging. Preserve existing published bytes.
2. Infrastructure changes need separate approval. `npm run deploy:aws` builds locally, modifies CloudFormation and uploads files. [Upload](deploy/upload.sh) can delete objects and invalidates caches. Use the approved tag workflow for releases. Check compatibility across old and new assets before rollout.
3. Check the run, published digests, deployed version and JS, canonical site, exact www redirect and a safe functional check. A generic page match alone is insufficient. Report partial releases by destination. Before retrying, verify actual state and repeat only the failed safe check if already live. Direct upload instructions in the guide describe technical effects. A new deployment or rollback requires fresh approval and a compatible tested version through the release path.

## Maintainer records

- [ADR-GAPS.md](ADR-GAPS.md) is optional during development. When resolving a known gap, verify and update it in the same change, retaining remaining issues. [ADR-CRITICAL-TASKS.md](ADR-CRITICAL-TASKS.md) lists proposals. Only the maintainer assigns work.
- For shared decisions in the maintainer environment, use LogsMe via MCP. Find the project and subject with `search_notes`, confirm location with `get_note_context` and read relevant notes with `get_note`. Separate proposals from approved decisions. When an agent is addressed by name, use `load_agent` and clarify only ambiguous matches. Keep the role until explicitly changed. For a specific task call `load_mission` with `task_id`, adding `include_agent: false` only if a role is already selected. Assignments and snapshots do not change that role. Ordinary development needs no task.
- Follow the selected instructions and explicit embeds within higher-level rules and actual permissions. Read only relevant skill notes or `SKILL.md` via `read_attachment`, verifying version and hash. Report missing sources and pause only dependent work. Keep operational decisions in the repository. For an assigned LogsMe task use `get_task` to check status and active runs before resuming. Deliver results, checks and limits via `add_task_comment` and update status with `task_command` only within the assignment. Do not send external messages without authorization.
