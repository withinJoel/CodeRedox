# Code Redox developer guide

Start with the [source setup](../README.md#build-from-source) and
[repository instructions](../AGENTS.md). For a first run, open a small,
disposable Git repository with a committed JavaScript file. A line such as
`// TODO: handle empty input` gives you a finding to trace through the app.

## From folder selection to findings

1. [The renderer](../src/renderer/app.js) opens a folder via
   `window.api.openProjectDialog()` or uses `openProjectPath()` for a recent
   project. [The preload bridge](../src/preload/index.js) maps both calls to
   `project:open`. [The main process](../src/main/index.js) handles the request.
2. [ProjectService.open](../src/main/project-service.js) resolves the directory,
   hashes its path for the project ID, lists files and collects metadata.
   It loads disabled checks and indexes any cached issues. The renderer's
   `enterProject` can display those results while it requests `scan:start`.
3. On a cache miss, `startScan` resets each check and runs up to four enabled
   checks concurrently. Knip handles dead code, JSCPD handles duplication and
   Prettier handles formatting drift. Most built-in rules run through
   [code-quality-worker.js](../src/main/workers/code-quality-worker.js).
4. The renderer filters events by project ID. `scan:progress` updates status.
   For `scan:results`, a per-check reset clears old findings, an append adds
   streamed issues and a completed check replaces its list. The final
   `results` object replaces the entire map. Appending the completed list
   would duplicate streamed findings.

## Cache and finding identity

Scan snapshots live under Electron's `userData/projects/<projectId>.json`.
The cache must contain results and match all three inputs below.

| Input | What to check when debugging |
| --- | --- |
| `SCAN_VERSION` | Bump it when older results would be misleading after a code change. |
| Check configuration | The signature joins sorted disabled check IDs. |
| File fingerprint | The hash uses relative paths, modification times and sizes from the project's file list. |

Reopen the folder after adding or removing files externally. Opening rebuilds
the file list, while `startScan` fingerprints the list it already has.

`ProjectService.issue` builds each ID from the project ID, check ID, normalized
relative path, line and reason. Moving a line or rewording a reason can change
the ID. The fixed count measures previous IDs missing from the current active
checks, so review the actual diff before treating a disappearance as a fix.

If a runner throws, the service emits an error status, returns an empty list
for that check and marks the final result `incomplete`. It skips the cache
write. Check for errors before interpreting a lower count.

## Adding a check

Follow `todo-debt` through the code for a line-oriented rule.

1. Add a stable ID, label, command and group to `CHECKS` and a matching entry
   to the `runners` map in `startScan`. Use `runCodeQuality` for a rule that
   fits the existing source worker.
2. Add a case to the worker's `inspect` switch and implement the detector.
   Review the file filters at the bottom of the worker. Return findings with
   a one-based line and a specific reason. The worker adds the relative path
   and emits one JSON event per line on stdout. Keep diagnostics off stdout.
3. Let the service add snippets and IDs. Preserve the redacted snippet path
   for secrets. Review [repair prompts](../src/main/prompts.js) and search
   the renderer and service for any check-specific grouping or scoring.
4. Add positive and negative fixtures in
   [code-quality-worker.test.js](../test/code-quality-worker.test.js).
   The helper launches the worker against a temporary file list. Adapt the
   sample extension if the rule targets markup or configuration files.
5. Review cache compatibility, then run the focused test and full suite.

```sh
node --test test/code-quality-worker.test.js
npm test
```

For a desktop smoke test, run `npm start`, open the fixture, inspect the
reported file and line, disable the check and verify its findings disappear
after scanning. Re-enable it, then reopen the unchanged folder to exercise
cache reuse.

## Reviewing changes to an opened project

- **Direct actions** include Prettier formatting, [package management](../src/main/package-service.js)
  and [empty artifact cleanup](../src/main/empty-artifact-service.js).
  Cleanup checks the path and rechecks emptiness at deletion time. Test a
  stale finding by adding content between detection and cleanup.
- **Codex chat** uses a read-only CLI sandbox for Ask and workspace write
  access for Work. Even Ask requires the app to write a temporary Markdown
  request in the opened folder. The service attempts to remove the file in
  a `finally` block. Work tells the renderer to scan again.
- **Single-finding repair** checks that the issue belongs to the project.
  With a Flight Plan, the service captures a Git baseline before invoking
  Codex and builds a receipt afterward. The renderer's `runCodexFix` requests
  a fresh scan and checks whether the original ID remains. Review the receipt
  alongside the diff and project tests. Existing local edits make attribution
  harder, so start receipt tests with a clean fixture.
