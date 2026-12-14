<p align="center">
  <img src="icon.svg" width="88" height="88" alt="DBNexa logo">
</p>

<h1 align="center">DBNexa</h1>

<p align="center"><strong>AI-Powered Database Intelligence</strong><br>
Your Data. Your AI. Your Answers.</p>

<p align="center">
  <a href="https://github.com/P07awan/DBNexa/releases/latest"><strong>Download the latest release</strong></a> · <a href="https://dbnexa.netlify.app">Website</a>
</p>

---

**Ask your database anything.** DBNexa is a desktop app that turns plain-language questions into safe, validated SQL for **PostgreSQL, MySQL, SQL Server and SQLite**, and answers with tables, charts and plain words. The AI can run entirely on your own computer.

## Download

| System | File |
| --- | --- |
| Windows 10/11 (64-bit) | [DBNexa-Setup.exe](https://github.com/P07awan/DBNexa/releases/latest/download/DBNexa-Setup.exe) (installer, no admin rights needed) |
| Windows 10/11 (64-bit) | [DBNexa-Portable.exe](https://github.com/P07awan/DBNexa/releases/latest/download/DBNexa-Portable.exe) (no installation) |
| Linux x64 | [DBNexa.AppImage](https://github.com/P07awan/DBNexa/releases/latest/download/DBNexa.AppImage) |
| macOS | Coming soon |

Everything is included; you don't need Python or Node.js. For local, private AI, install [Ollama](https://ollama.com) separately. Checksums (`SHA256SUMS.txt`) are attached to every release.

## Features

- **Plain language to SQL:** dialect-aware queries with an explanation, validated before they run.
- **AI Chat:** conversations with follow-up questions, streamed answers and the SQL behind every answer.
- **Charts and dashboards:** bar, line, area, pie and KPI views from real results, pinned charts that re-run live, and CSV export.
- **Safe by design:** read-only by default, with every query parsed and checked and a time and row limit. You can block tables or columns.
- **Private AI:** local models through Ollama; OpenAI and OpenAI-compatible providers in Cloud AI mode, with personal-data masking.
- **Write mode (opt-in):** create databases and tables or change rows. Each change is shown first and runs only after you confirm it.
- **No telemetry:** credentials stay in your operating system's credential store.

## Early access notes

- **Not code-signed yet.** Windows SmartScreen may say "Windows protected your PC". Choose *More info → Run anyway* only if you downloaded DBNexa from this repository's releases.
- **Small local models** handle everyday questions well but can get complex questions wrong. DBNexa always shows the SQL and the rows behind an answer.
- **Linux:** saving passwords needs a Secret Service (GNOME Keyring or KWallet).

## Feedback

Found a problem or have an idea? Open an [issue](https://github.com/P07awan/DBNexa/issues).

---

© 2026 DBNexa. All rights reserved.
