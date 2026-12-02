# Changelog

All notable changes to Component Check are documented here. This project
adheres to [Semantic Versioning](https://semver.org).

## 6.0.0-beta.2 - 2026-12-02

### Changed
- Reads general config with `Cms::config()` instead of the Yii2 adapter's deprecated `Craft::$app->getConfig()->getGeneral()`.

## 6.0.0-beta.1 - 2026-11-23

Version numbers now follow Craft: **6.x is for Craft 6**, the 1.x line stays
on Craft 5 and keeps getting fixes.

### Changed

- **Craft 6 (beta).** Requires Craft 6 with the Yii2 adapter and PHP 8.5.
- Commands are Artisan commands: `php artisan craft:component-check:test`
  (`ddev artisan …` on DDEV). Every command the plugin prints — hints, errors,
  MCP messages — comes in that form, as Craft's own `TerminalCommands` words it.
  The overview is `craft:component-check:default`.
- Block markers are signed with `APP_KEY`. Craft 6 has no `securityKey`; without
  this every run quietly fell back to page-level checks.
- Craft's MCP server is Craft 6's: tools, the audit check and the instructions
  register through `CapabilityRegistry`, `CheckRegistry` and
  `CollectingAdminInstructions`. Tool names follow Craft 6:
  `component_check_results`, `component_check_usages`,
  `component_check_screenshot`; the check is in `content_model_audit`.
- With Component Map, `--changed` / `--since` call
  `artisan craft:component-map:impact`.

## 1.2.0 - 2026-11-08

### Added

- **Craft's MCP server (Craft 5.12+).** Component Check adds what only a
  browser run knows, all read only:
  - instructions in `info.get`: the mode, the last run and whether templates
    changed since, the snapshot `test` compares against, how to run a check;
  - `component-check.results`: the last run, case by case, failures first,
    with reasons and screenshot paths;
  - `component-check.usages`: the live pages each block is on, and which a
    run tests;
  - `component-check.screenshot`: a block now and in the snapshot, as images;
  - the check `component-check-coverage` in `content-model.audit`: blocks the
    snapshot no longer covers, and blocks without markers.

  Only for control-panel users, never where the mode is `off`. Nothing changes
  on Craft before 5.12; if a later Craft no longer accepts these, they are
  left out and a warning is logged, and the site's MCP server keeps working.

### Fixed

- After the site's time zone changed, `test` reported every block in the
  snapshot as “edited after the snapshot” and stopped comparing it. Dates are
  now compared as moments, not as text.

## 1.1.0 - 2026-10-05

### Added

- **A shared baseline for CI.** The new `snapshotPath` setting (env
  `COMPONENT_CHECK_SNAPSHOT_PATH`) and `--snapshot-path` option on `snapshot`,
  `test` and `watch` keep snapshots in a folder of your choice — commit it, and
  CI compares every pull request against it. See “A shared baseline” in the
  README for a GitHub Actions job.
- Snapshots record the browser and OS that took them. When `test` or `watch`
  compares in another environment, it says so, so that rendering differences
  are not taken for your change.

### Changed

- `snapshot --reset` deletes only the files an earlier snapshot wrote, not
  the whole folder — it may be a folder in your repository.

## 1.0.2 - 2026-09-29

### Fixed

- `watch` with Component Map installed re-checks only the blocks a saved
  template affects again. Component Map got no file names (Yii read the path
  as the value of `--json`), so every save fell back to checking everything.
- When Component Map cannot answer, `watch` shows its error message instead
  of the whole command line.

## 1.0.1 - 2026-09-29

### Fixed

- `test --changed`, `--since` and `watch` no longer test everything because
  of files that never reach the browser. Docs, dotfiles (`.ddev/`, `.github/`,
  `.env`), `composer.json`/`.lock`, `package.json` and other lockfiles, and
  `config/project/` are listed as ignored instead; CSS, JS, PHP and anything
  in `web/` still test every component. A local setup with an uncommitted
  `composer.lock` used to make every `--changed` run a full one.

## 1.0.0 - 2026-09-29

First release.

### Added

- `component-check/discover`: every Matrix block on every live page,
  grouped by component, with the representative pages that would be tested and
  the block types that have no content anywhere.
- Sampling by variant (section, page type, site, filled-in fields, option
  values): as few pages as possible, every variant covered.
- `component-check/test`: Playwright runs on desktop (1440×900) and mobile
  (390×844). Page checks: HTTP status, uncaught JS errors, failed scripts and
  stylesheets, sideways scrolling. Component checks (with markers): rendered,
  has a size, fits the viewport, images load.
- Screenshots of the failing component and a Playwright trace for every failure.
- `--json` output and stable exit codes (0 passed, 1 regressions, 2 could not
  run) for CI and coding agents.
- `component-check/doctor`: checks mode, Node, Playwright, Chromium,
  output directory, site reachability and marker usage.
- Twig markers — `craft.componentCheck.start(block)` / `end()` and
  `craft.componentCheck.attributes(block)` — rendered only for signed test requests.
- `component-check/snapshot` and before/after comparison in `test`: per block
  and viewport, geometry and computed style are recorded and compared, and
  changes are reported in words (“h1: width 334→1200px, now cut off by
  235px”), with before/after screenshots. Blocks whose content was edited
  after the snapshot are not compared. Snapshots are local
  (`storage/component-check/snapshot`).
- `component-check/watch`: snapshots the components once, keeps a browser
  open and re-checks them on every save, printing what changed and what got
  fixed since the previous save. Keys: `r` run, `s` new snapshot, `q` quit.
  Polls for changes (`watchPaths`, `watchIgnore`, `watchInterval`), so it works
  across the DDEV mount.
- With [Component Map](https://plugins.craftcms.com/component-map) installed:
  `test --changed` (uncommitted changes) and `test --since=<branch>` test only
  the blocks rendered through the changed templates — everything when CSS, JS
  or PHP changed — and `watch` re-checks only the blocks a saved file affects.
- `php craft component-check` lists the commands and the current mode.
- Layout heuristics — sideways scrolling, overflow, text cut off by
  `overflow: hidden` — are warnings, not failures: they cannot know what the
  design intends. A change against a snapshot fails instead.
- Modes `off` / `readonly` / `full`, following `allowAdminChanges` unless set
  explicitly (`COMPONENT_CHECK_MODE`).
