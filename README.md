# dsh-usage-stats · Usage Statistics

[中文文档](README.zh-CN.md) · [GitHub](https://github.com/ailawu0409/dsh-usage-stats) · [Releases](https://github.com/ailawu0409/dsh-usage-stats/releases) · [Issues](https://github.com/ailawu0409/dsh-usage-stats/issues)

[![CI](https://github.com/ailawu0409/dsh-usage-stats/actions/workflows/ci.yml/badge.svg)](https://github.com/ailawu0409/dsh-usage-stats/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A community plugin for DeepSeek Harness that adds a **Usage Statistics** section to Settings: token totals, per-session usage, activity, chat duration, and model share for local sessions.

> **Unofficial plugin:** Not affiliated with or endorsed by DeepSeek. DSH extension APIs may change between releases.
>
> **Version note:** the version in `package.json` (currently `0.4.2`) is the plugin version, not the host version. The manifest declares no host version constraint, so the compatibility notes below are advisory.

## Features

- **Overview**: three lifetime metrics — total tokens, peak tokens in a single day, and longest chat — independent of the trend range.
- **Token activity heatmap**: a GitHub-style weekly grid with Daily / Weekly / Cumulative color modes. Hover a cell for the date and the value in the active mode; the summary line follows the mode and reports only the range the grid actually draws. Cells keep their size, so the grid shows 13–53 weeks depending on the panel width.
- **Daily token trend**: smooth model-colored lines for Last 7 days / Last 30 days (8 or 31 points including today, at most 8 date labels, the six models with the most tokens in the range). Hover shows a vertical cursor and that day's per-model breakdown.
- **Model usage**: a donut chart with the top five models plus an aggregated "Other models" segment, and a list using the same shares.
- **Usage by session**: Sessions that still exist (archived ones included) ranked by token usage (up to 200 rows, scrolled inside the card), each showing its title, last active day, and a usage bar relative to the busiest listed Session. Deleted and subagent Sessions are not listed; a Session without a title is shown as "Untitled session · short id". Reopen the page or press **Refresh** after deleting or archiving.
- **Fits the host**: follows the light/dark theme and official font, ships a Chinese/English UI, and appears in Settings navigation (below Archived sessions).
- **States, refresh, and footer**: first load shows a skeleton, no usage shows an empty state, a first-load failure shows a full-page error with retry, a failed refresh keeps the existing data and shows one retryable banner, and a rendering crash is contained by an error boundary. The sticky **Refresh** button in the bottom-right corner triggers a full re-scan of every currently listed Session, not just a redraw. The footer reports the counted sessions, skipped sessions, a truncation notice when the cap is hit, and the local-only data source.

## Compatibility

- Verified against DeepSeek Harness `0.3.0-rc.3` (desktop); that release or newer is recommended. Light and dark presentation comes from the host's `useTheme` slot prop and falls back to light when the host does not supply it.
- Per-session titles come from the host's session-list service; when it is unavailable titles fall back to the short id and the other statistics still work. Settings navigation icons need DSH 0.2.2 or newer; older hosts show the default gear without error.
- The host requires Node.js 24.22.3 or newer in the 24.x line, or Node.js 26.13.1 or newer; the plugin's own development and tests still run on Node.js 22 or newer. There are no third-party runtime dependencies and no build step.
- The Settings UI is available in English and Chinese. DSH ships eight interface languages (zh, en, ja, es, fr, de, ru, pt); the other six fall back to English for this plugin.

## Install

Open DeepSeek Harness Desktop once so its `desktop` profile exists, then fully quit the application before running any `dsh plugin --profile desktop ...` command. The command manages the profile and must not run while the app is using it.

From GitHub:

```sh
dsh plugin --profile desktop add github:ailawu0409/dsh-usage-stats
```

To install a specific release, use its tag, for example:

```sh
dsh plugin --profile desktop add github:ailawu0409/dsh-usage-stats#v0.4.2
```

For local development, link the package directory into the profile:

```sh
dsh plugin --profile desktop add /path/to/dsh-usage-stats
```

Use `github:<your-account>/dsh-usage-stats` for a fork. Restart DeepSeek Harness, then open **Settings → Usage Statistics** (below Archived sessions). If you use a profile other than `desktop`, replace `desktop` consistently in these commands.

### Upgrade

Back up important local data, fully quit DeepSeek Harness, run the installation command again to fetch the desired revision, and restart the application. Check the [release notes](https://github.com/ailawu0409/dsh-usage-stats/releases) before upgrading. Existing plugin cache files are not intentionally cleared by an upgrade.

### Uninstall

Fully quit DeepSeek Harness, then remove the package and restart:

```sh
dsh plugin --profile desktop remove dsh-usage-stats
```

Removing the package does not delete the plugin's cache file. To remove the remaining local statistics as well, delete `<profile>/plugin-state/usage-stats-cache.json` while the app is not running.

## Data source and accounting

All data comes from **local session logs** (read-only; no network access and nothing is uploaded). The plugin reads through the host's session services; the only file it writes is its own fold cache.

- Total tokens: sum of `usage` on every `assistant/message` in the Sessions the host still stores (`totalTokens` when present and positive, otherwise `inputTokens + outputTokens`).
- Peak tokens: highest single-day usage, using the local time zone calendar day.
- Longest chat: the maximum, within one session, of the summed completed `turn/start → turn/end` durations, so idle time across an overnight gap is not counted.
- Turns: counted on the **start day** of `turn/start`; a turn that crosses midnight counts on the day it started.
- Model label: `message.source.model`, falling back to `source.provider`, then `unknown`.
- Deduplication: forked sessions skip the prefix inherited from their parent, so they are not counted twice.
- Lifetime totals vs detail window: totals, peak, longest chat, and model usage come from **all** folded history. Only the per-day detail sent to the Client is limited to a lookback of about 400 days (today plus the preceding 400 days), which covers the 53-week heatmap and both trend ranges.
- Session scope: only Sessions currently in the persistence listing are counted — archived and unarchived alike. A deleted or otherwise removed Session drops out of totals, peak, heatmap, trend, model share, and the per-Session list on the next scan or **Refresh**. A failed read or a `migration-required` Session never makes accumulated values shrink — the previous result is retained, and only Sessions that have never been counted are reported as skipped.
- Session list: Sessions that are still listed in persistence, are not subagent children, and have a token total above zero become rows (archived Sessions included). Rows are ordered by token usage and capped at 200. Titles come from the host's Session-list projections (the same titles the sidebar shows); a missing title falls back to "Untitled session · short id". The list does not depend on the Workspace registry.
- Cap: one scan reads and folds at most 20,000 **currently listed** Sessions; already-cached entries beyond the cap are still counted, uncached ones are not.

## Privacy and local data

The plugin has no telemetry, analytics, or network requests. It reads local session logs read-only through DeepSeek Harness's session services and writes only one file per profile:

- `<profile>/plugin-state/usage-stats-cache.json` — folded per-session token counts, per-day model buckets, turn counts, chat durations. The cache keeps only Sessions that are still listed and contains session IDs and model names but no message text, prompts, titles, or credentials.

Each DSH profile has its own `plugin-state` directory. The cache is loaded into memory once at plugin startup; later scans do not re-read the file. To clear all history, **fully quit DeepSeek Harness, delete the cache file, then restart the app** — deleting it while the app is running does not clear the in-memory cache, and the next scan rebuilds it from the current Session listing. Treat the cache as local data and do not attach it to public issues without review.

## Performance and cache

- Opening the page is incremental: only Sessions changed since the last scan are re-read.
- **Refresh** re-reads every currently listed Session and bypasses the short failure cooldown for unreadable Sessions, so it can take longer than a normal open. Scans are bounded and concurrent requests share one in-flight scan.
- The plugin warms the statistics shortly after startup, so the first open is usually served from the cache.

## Troubleshooting

- **Usage Statistics is missing from Settings.** Confirm the package is installed in the active profile and restart DeepSeek Harness.
- **The page says usage statistics are unavailable.** The Client could not mount or call the Host Remote. Refresh the page, verify the host version and the profile plugin, then restart DeepSeek Harness.
- **Some sessions are skipped.** A log could not be read or is marked `migration-required`; the plugin keeps any previous result and reports only sessions that were never counted. Failed reads are retried later or when you press Refresh.
- **Refresh failed but the old numbers remain.** This is intentional: a failed refresh must not clear existing data. Retry, and restart the app if the error persists.
- **Usage by session is missing or its titles are stale.** The page has not scanned since a Session was deleted or archived, or the host's session-list service is unavailable (titles only). Press Refresh; missing titles fall back to the short id while the other statistics continue to work.
- **Clearing history did not work.** Fully quit DeepSeek Harness before deleting the cache file, then restart — see [Privacy and local data](#privacy-and-local-data).

## Development

```sh
npm run check       # node --check index.js client.js
npm run test:host   # host tests only
npm run test:client # client tests only
npm test            # host + client tests
npm pack --dry-run  # inspect published files
```

There are no third-party runtime dependencies. Tests use temporary directories and fake services and never touch real session data. CI runs `npm run check` and `npm test` on ubuntu/windows with Node 22 and 24, plus a package job that runs `npm pack --dry-run`.

## Structure

| File | Purpose |
| --- | --- |
| `index.js` | Host half: scans session logs, folds statistics, per-session list (archived included), durable cache, Remote service |
| `client.js` | Client half: settings page, heatmap/trend/donut charts, per-session usage list, hover cards, i18n, navigation icon slot |
| `cordis.patch.yml` | Plugin row registration |
| `locale/*.json` | Plugin manifest title and description |
| `icon.svg` | Plugin icon |
| `package.json` | Exports, DSH plugin configuration, `files` manifest and scripts |
| `test/host.test.mjs`, `test/client.test.mjs` | Host / Client tests |
| `AGENTS.md` | Development-agent guide, in Chinese |
| `CONTRIBUTING.md`, `SECURITY.md` | Contribution guide and security policy |
| `.github/workflows/ci.yml` | CI matrix and package check |

`npm pack --dry-run` publishes 10 files: `index.js`, `client.js`, `cordis.patch.yml`, `locale/en.json`, `locale/zh.json`, `icon.svg`, plus npm's automatic `package.json`, `LICENSE`, `README.md`, and `README.zh-CN.md`. `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`, the CI workflow, and the tests stay in the repository.

## Known limitations

- Deleting a Session reduces the totals: statistics cover only Sessions that still exist (archived or not), so a deleted Session drops out on the next scan.
- Clearing history requires a full host restart — see [Privacy and local data](#privacy-and-local-data).
- Token accounting differs from ZCode: this plugin prefers `usage.totalTokens`, otherwise `inputTokens + outputTokens`; ZCode's `computedTotalTokens` is `input + cache + output`, so the numbers can differ. ZCode keeps raw usage detail for 30 days by default; this plugin keeps lifetime totals and limits only the per-day detail to about 400 days.
- The "Last 7 days" trend plots 8 points and "Last 30 days" plots 31 points; the date axis shows at most 8 labels, and only the six models with the most tokens in the selected range are drawn.
- The 20,000 cap applies to currently listed Sessions per scan; Sessions beyond the cap with a cached fold are still counted.
- The "Usage by session" list shows at most 200 rows and reflects the Session set of the last scan; archived Sessions are included.
- On a narrow settings panel the heatmap shows fewer weeks instead of shrinking cells, so a full year is not visible on narrow panels.
- The empty state appears when total tokens are zero; after upgrading, the first scan drops deleted Sessions, so the totals can be lower than before.

## Contributing and security

- [Contributing guide](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## License

MIT, see [LICENSE](LICENSE).
