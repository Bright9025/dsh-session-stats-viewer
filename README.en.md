<div align="center">

# 📊 DSH Session Stats Viewer

[English](https://github.com/Bright9025/dsh-session-stats-viewer/blob/main/README.en.md) | [简体中文](https://github.com/Bright9025/dsh-session-stats-viewer/blob/main/README.md)

A **DeepSeek Harness (DSH)** plugin that adds a **Session statistics** page to the Web sidebar: token usage, estimated cost, cache hit rate, daily usage, session ranking, conversation performance, and DSH runtime health.

[![DeepSeek Harness 0.4.1-alpha.2](https://img.shields.io/badge/DeepSeek%20Harness-0.4.1--alpha.2-4f7cf7)](https://github.com/deepseek-ai/deepseek-harness)
[![npm](https://img.shields.io/npm/v/@bright9025/dsh-session-stats-viewer?logo=npm&color=cb3837)](https://www.npmjs.com/package/@bright9025/dsh-session-stats-viewer)
[![License: MIT](https://img.shields.io/badge/License-MIT-22b394.svg)](https://github.com/Bright9025/dsh-session-stats-viewer/blob/main/LICENSE)

[![Node](https://img.shields.io/badge/Node-%E2%89%A520-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-%23FE5196?logo=conventionalcommits&logoColor=white)](https://conventionalcommits.org)
[![Listed on dsh-plugin.org](https://dsh-plugin.org/badges/listed.svg)](https://dsh-plugin.org/plugins/bright9025/dsh-session-stats-viewer)

> DSH plugin · read-only statistics · no third-party dependencies · daily FX with automatic fallback

</div>

## ✨ Features

- 📈 **Overview** – total tokens, estimated cost, session count, and cache hit rate for the last 24 hours / 7 / 14 / 30 days or all time.
- 💰 **Readable average price** – automatically scales the unit across `1M / 10M / 100M / 1B tokens` so the number stays meaningful.
- 🕐 **DeepSeek peak/off-peak and model-aware pricing** – Flash and Pro use the official peak/off-peak table (weekdays 09:00–12:00 and 14:00–18:00 Beijing time are peak), priced per hour and model; other vendors use configurable prices.
- 🧾 **Cost detail display mode** – totals only by default; turn on "Cost breakdown" in settings to show unit price / usage / amount per token kind, the average price, and the peak/off-peak label.
- 💱 **Default currency follows the language** – Chinese opens in CNY, every other language opens in USD; the USD rate is fetched once a day with a fixed fallback, and a manual switch is kept for the current visit.
- 💳 **Account balance** – shows the DeepSeek account balance to the left of the time-range controls and follows the CNY/USD switch; the Host resolves `DEEPSEEK_API_KEY` through DSH credentials (or the environment) and calls the official balance endpoint, so the key never reaches the browser; shows `Balance —` when unavailable.
- 🗓️ **Daily usage** – stacked bars for input miss, cache read, cache write, and output tokens; hover any bar for the full date and breakdown.
- 🏆 **Session ranking** – sort by tokens, turn time, or cost; the primary number follows the selected sort, and each row shows its workspace and turn count.
- ⚡ **Conversation performance** – average turn, first-token latency, output speed, and tool error rate.
- 🖥️ **DSH runtime** – process CPU (per core and machine-wide), RSS / heap, event-loop p99, uptime, PID, and Node version, sampled every 5 seconds.
- 🎯 **Titles match the sidebar** – titles come from DSH's `title` projection instead of raw logs or the first message.
- 🌐 **Follows the DSH language** – the sidebar entry and page copy follow Settings → General → Language, with Simplified Chinese, English, Japanese, Spanish, French, German, Russian, and Portuguese dictionaries.
- 🚀 **Snapshot first, then incremental refresh** – the page paints the previous snapshot immediately and re-reads only changed Sessions in the background.

## 🖼️ Screenshot

| Light | Dark |
| --- | --- |
| ![Session statistics overview in English, light theme](https://raw.githubusercontent.com/Bright9025/dsh-session-stats-viewer/main/docs/screenshots/overview-en-light.png) | ![Session statistics overview in English, dark theme](https://raw.githubusercontent.com/Bright9025/dsh-session-stats-viewer/main/docs/screenshots/overview-en-dark.png) |

## 📁 Project structure

```text
dsh-session-stats-viewer/
├── src/
│   ├── index.js            # Host: log fold, snapshot cache, runtime sampler, /api route
│   └── client.js           # Client: sidebar icon and statistics page (single browser module)
├── test/
│   └── stats.test.js       # Fold, range, average-price, and workspace tests
├── locale/
│   ├── en.json             # Plugin display metadata (English)
│   └── zh.json             # Plugin display metadata (Chinese)
├── docs/
│   └── screenshots/        # README screenshots
├── cordis.patch.yml        # Inserts the Host plugin row
├── icon.svg                # Plugin artwork
├── package.json
├── LICENSE
├── README.md
├── README.en.md
└── CONTRIBUTING.md
```

- **No build step** – both halves are plain JavaScript loaded directly.
- **No runtime dependencies** – only Node built-ins and DSH services.
- **Strictly read-only** – never appends, edits, archives, or deletes Session data.

## 🚀 Installation

### Requirements

- DeepSeek Harness (DSH) Desktop or Web GUI with a Web-enabled profile
- Compatible with DSH `0.2.2-rc.5`–`0.2.x`, `0.3.0-rc.2` and later `0.3.x`, or `0.4.0-rc.2` and later `0.4.x` releases (verified on `0.4.1-alpha.2`)
- No extra service or API key
- Node.js ≥ 20 for development and tests only

### Option 1: install from npm (recommended)

```bash
dsh plugin --profile <profile> add @bright9025/dsh-session-stats-viewer
```

Package page: <https://www.npmjs.com/package/@bright9025/dsh-session-stats-viewer>

Alternatively, ask in a DSH conversation:

> Install the npm package `@bright9025/dsh-session-stats-viewer`

Refresh the DSH page afterwards. **Session statistics** appears in the left sidebar below **Automation**.

### Option 2: install from source (development)

1. Clone the repository to a stable directory (not a temporary downloads folder):

```bash
git clone https://github.com/Bright9025/dsh-session-stats-viewer.git
```

2. In a DSH conversation, send (replace the path with yours):

> Install this directory as a local bundle: `C:\path\to\dsh-session-stats-viewer`

The agent calls `plugin_manager install_bundle` for you. Use the source install for development and the npm install for everyday use; do not install both at once.

### Verify the installation

- A **Session statistics** entry appears in the left sidebar;
- The plugin is listed under **Settings → Plugins**;
- Opening the page shows total tokens, estimated cost, and recent session data.

If the entry is missing, refresh the page first; restart DSH if it still does not appear.

### Upgrade and uninstall

- **Upgrade**: reinstall when a new version is available (uninstall the old one, then run the install command again); for the source install, `git pull` and reinstall.
- **Uninstall**: **Settings → Plugins → Session statistics → Uninstall**. Uninstalling removes the plugin only; it never deletes Session data.

> Published on npm. Node.js is only needed for tests, not for installation or use.

## 🧭 Usage

1. Click **Session statistics** in the left sidebar.
2. Switch the time range and currency at the top. Chinese opens in CNY; other languages open in USD, converted with a rate fetched once a day (falling back to `cnyPerUsd`).
3. Hover a bar for the full date and the four token kinds.
4. Switch the ranking between **By tokens / By time / By cost**; click a row to open that Session.
5. The page refreshes every 20 seconds and immediately after a range change.

## ⚙️ Configuration

Costs are **estimates**. DeepSeek models use the built-in official peak/off-peak prices (CNY per 1M tokens): Flash off-peak `0.02 / 1 / 4`, peak `0.04 / 2 / 8`; Pro off-peak `0.15 / 4.5 / 13.5`, peak `0.3 / 9 / 27` (cache read / cache miss / output; cache writes are billed at the cache-read price). Other vendors use the following prices, editable in settings; the Host also accepts the page's override:

| Field | Default | Meaning |
| --- | --- | --- |
| `input` | 0.5 | uncached input |
| `cacheRead` | 0.05 | cache-read input |
| `cacheWrite` | 0.5 | cache-write input |
| `output` | 2 | output |
| `cnyPerUsd` | 7.2 | fixed CNY per US dollar (fallback when the live rate fails) |
| `liveRate` | `true` | fetch a USD→CNY rate once a day; fall back to `cnyPerUsd` on failure |

When `liveRate` is enabled the plugin calls `open.er-api.com` once a day. Offline or failed
requests automatically use `cnyPerUsd`; set `liveRate: false` to keep the exchange rate fixed.

### Display settings

The gear button at the top right opens display settings:

- **Cost breakdown**: off by default (total only); on shows unit price / usage / amount per token kind, average price, and the peak/off-peak label
- **Other model prices**: input / cache-read / cache-write / output prices for non-DeepSeek models (CNY / 1M tokens)
- **Live exchange rate**: turn it off to use the editable fixed rate below (CNY / USD)
- **Composer cost**: show or hide the session-cost pill below the composer
- **Turn cost**: show or hide the estimated cost in each turn's action row
- **Remember time range**: reopen with the last range (for example, keep 14 days)

Preferences live in the browser's `localStorage` and affect only this browser; the Host's
`pricing.liveRate` controls whether a live rate may be fetched. The same display settings also appear in the Session statistics → Settings area of the DSH Plugins view, and changes stay in sync.

### Account balance

The balance appears to the left of the time-range controls and follows the CNY/USD switch. The Host resolves `DEEPSEEK_API_KEY` through DSH's credentials service (falling back to the same-named environment variable), calls `https://api.deepseek.com/user/balance` server-side, and never sends the key to the browser.

- Refreshed every 2 minutes; the Host caches for 60 seconds
- Requires a DeepSeek API key; an account-login-only setup shows `Balance —`
- Hover the balance to see why it is unavailable

To override, add a matching entry for `session-stats-page` in the profile's `cordis.patch.yml`
(a matching override replaces the complete config, so include every field), then restart DSH.

## 🧠 How it works

- **Source of truth**: the Host reads Session logs through `ctx.sessionQuery` and folds them into hourly token / turn-time / first-token / tool-result buckets.
- **Titles**: read from `ctx.sessionQuery.observeSession(...).projections.values.title`, the same `title` projection the sidebar uses.
- **Workspaces**: the Session `cwd` is matched against `ctx.workspaceRegistry.list()`.
- **Incremental folds**: each Session fold is cached by its `ctx.sessionPersistence` revision, so a refresh only re-reads changed Sessions.
- **Snapshot**: the full fold is written to `$DSH_HOME/cache/session-stats/fold-v2.json`; after a restart the page shows it first, then refreshes in the background.
- **Endpoint**: `POST /api/session-stats.data`, mounted behind DSH's browser authentication, returns only the selected range's aggregate view.
- **Client**: registered in the `sidebar.panellist` and `main` slots and styled with DSH theme tokens; no external UI library.

## ⚠️ Limitations

- **Costs are estimates** based on token prices, not an actual bill.
- **Runtime metrics describe the DSH process**, not the whole machine; only the "Machine" CPU line is machine-wide.
- **First cold start is slower** when no snapshot exists; later starts paint the snapshot first.
- **All time starts at the earliest record**; with only 21 days of history it is shorter than the fixed 30-day window, though the totals are identical.
- **Workspace labels need a `cwd` match**; unmatched Sessions show only the turn count.

## 🧪 Development

```bash
npm test
```

Tests use Node's built-in `node:test` and cover folding, time ranges, average price, workspace mapping, empty data, and the key/placeholder completeness of all eight locale dictionaries.

Manual verification:

1. Install the folder as a local bundle in a test profile;
2. Open **Session statistics** and check ranges, the three sorts, hover details, and the currency switch;
3. Restart DSH and confirm the first paint comes from the snapshot before refreshing.

## 🙏 Inspiration and credits

The idea and UI design for this plugin come from the official DeepSeek Harness Bilibili video **"大家好，这里是 DeepSeek Harness，正式入驻 B 站！"** ("Hello everyone, this is DeepSeek Harness, officially joining Bilibili!") at **01:21**, where the original **Session statistics** panel is shown.

- [Chinese version (01:21)](https://www.bilibili.com/video/BV1i24P6rEmt/?share_source=copy_web&vd_source=1ef93e8537ab9d0874fa2d209de81fd0&t=81)
- [English version (01:21)](https://www.bilibili.com/video/BV1i24P6rEmt/?p=2&share_source=copy_web&vd_source=1ef93e8537ab9d0874fa2d209de81fd0&t=81)

This project is an independent community implementation and is not affiliated with the video authors or DeepSeek. The interface is a functional and visual reference only; no assets or code from the video were copied.

## 📄 License

[MIT License](https://github.com/Bright9025/dsh-session-stats-viewer/blob/main/LICENSE).

## 🤝 Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](https://github.com/Bright9025/dsh-session-stats-viewer/blob/main/CONTRIBUTING.md) first.

## 📧 Contact

- Bugs / feature requests: GitHub Issues
- Security reports: contact the maintainer privately; do not post exploit details in a public issue
