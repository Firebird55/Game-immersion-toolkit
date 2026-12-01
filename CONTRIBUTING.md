# Contributing

Issues and pull requests are welcome. Describe the problem and expected behavior, use synthetic examples, and remove personal paths and account information from reports. Report vulnerabilities privately through the repository's Security tab rather than a public issue.

Fork the repository, create a focused branch (agents use `codex/`), and install Node.js 24 with `npm ci`. Use a GitHub noreply commit email. Read AGENTS.md and RELEASE.md, preserve unrelated work, and commit each completed logical change after relevant checks.

Fetch the actual PR target, then run `npm run dev:doctor -- --base <target-remote>/<target-branch>` and `npm run check:changed -- --base <target-remote>/<target-branch>` before submitting. For a fork targeting the upstream project this is normally `upstream/main`; verify the PR target instead of assuming `origin/main`. Use `npm run check:full` for an explicit comprehensive run. Unknown changes select the full gate. Account-write tests must use mocks; never include API keys or require another person's game installation. CI builds without credentials. Keep local data, game assets, recordings, screenshots of personal accounts and diagnostics outside Git.

Shared reader, lookup, reading settings and CSS are maintained in [Lexirise shared components](https://github.com/Firebird55/Lexirise-shared-components). Never edit consumer vendor copies. Propose shared changes there; the maintainer publishes a version and runs `npm run shared:update -- --version <version> --all` to test and commit both consumer integrations.

Changes to UI require Chromium/Firefox, desktop/mobile, keyboard, narrow containers, zoom and Shadow DOM checks as applicable. After the build, run node scripts/browser-e2e.mjs and node scripts/setup-e2e.mjs; native prompts and account writes use mocks in browser tests. Toolkit capture changes require synthetic resolution/DPI and crop-bound regressions. Keep Chinese game transcripts and Migaku mode separate.

Game adapters must verify bilingual text IDs and the original recording for each supported dub from explicit game references. Add synthetic tests for language checks, ambiguity, malformed bounds, missing sources, and updates. Honkai Impact 3rd's historical 4.7 reader is archived and unsupported. Honkai: Star Rail is an active live-service integration. Compatible catalogs refresh independently of toolkit releases. NTE native reader builds need the .NET 10 SDK. Keep compiled outputs in ignored local caches outside the game installation. [Data refresh validation](docs/game-data-updates.md) · [Adapter setup and verification](docs/nte-honkai-support.md)

By submitting original contributions you agree to license them under the included European Union Public Licence v. 1.2 (EUPL-1.2). Retain upstream notices for third-party work and document its origin. No copyright transfer or CLA is required.

The cross-platform integration scope consists of the six explicitly admitted live-service games in `platformScope.targets`. All other game readers are Windows only. Keep the Windows publisher/installed preparation status aligned with the actual adapter, then regenerate the README, installation and language guides. Credit each upstream text, format, mapping and audio source with its role, terms, region, release channel and dated verification. A new target needs an owner scope decision. Verify online preparation and original playback separately from running the game, capturing its screen and reading a transcript served by another device. Steam Deck, Linux, macOS and Android need evidence on the target host before a support claim changes. [Canonical game data](public/mobile-capture/games-data.json) · [Host roles and acceptance tickets](docs/desktop-platforms.md#game-integration-scope) · [Upstream sources](docs/live-service-sources.md)

Maintainers release from clean main with the documented release command, verify hosted checks, download packages, and verify checksums/provenance. Releases use GitHub-hosted Actions. Previously published release assets and tags are immutable; fix regressions with a new version.

Use a project `.venv` with Python 3.12 for backend checks. `PYTHON` explicitly overrides it; otherwise development commands use the project venv, then PATH. They never borrow a running companion's environment. `npm run dev:prepare` explicitly prepares generated mobile assets; `dev:doctor` only inspects prerequisites.

See [development checks](docs/development-checks.md) for selective validation, browser caching and generated language guides.
