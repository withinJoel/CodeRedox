# Working on Code Redox

This is the shared guide for coding assistants working in this repository.
Keep project instructions here. Tool-specific entry files should only point here.
For implementation details, see the [developer guide](docs/development.md).

## Getting started

Use Node.js 20 or newer and npm from the repository root. Run `npm ci` for a
fresh checkout. Use `npm start` to launch Electron and `npm test` to run the
Node test suite. Use `npm run package` when testing distribution builds.

## Where to make changes

- **Desktop UI** — Start in `src/renderer/app.js` for state, rendering and event
  handlers. Check `index.html`, `styles.css` and `findings.css` in that directory.
- **Electron API** — Trace `window.api` calls through `src/preload/index.js` to
  handlers in `src/main/index.js`. Keep Node and filesystem access out of the
  renderer. Expose individual operations and keep context isolation enabled.
- **Analysis** — Start with `CHECKS` and `ProjectService.startScan` in
  `src/main/project-service.js`. Follow the runner to `src/main/workers/` or
  the relevant service. Review `src/main/prompts.js` when changing a finding.
- **Repository actions** — Check `src/main/package-service.js` for dependency
  changes and `src/main/empty-artifact-service.js` for cleanup. Git evidence,
  Prettier actions and Codex orchestration live in `ProjectService`.

## Editing and verification

- Follow the surrounding JavaScript ES module style. Keep diffs focused,
  especially in the large renderer and project service files. Leave generated
  output and installed dependencies alone.
- Treat the folder opened in Code Redox as user data. Use a disposable fixture
  for write tests. Preserve project ownership checks, secret redaction, temporary
  file cleanup and the distinction between Ask and Work permissions.
- Keep check IDs consistent across metadata, runners, worker dispatch, prompts
  and UI references. Review `SCAN_VERSION` when changing cached results or rule
  behavior. See [adding a check](docs/development.md#adding-a-check).
- Add regression cases under `test/` for behavior changes. Run `npm test` and
  exercise affected desktop flows with `npm start` for UI or IPC changes.
  Report what was verified and any checks that could not run.
- Update the [README](README.md) for user-facing changes and the developer
  guide for changes to internal workflows.
