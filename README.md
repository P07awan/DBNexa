<p align="center">
  <img src="icon.svg" width="88" height="88" alt="DBNexa logo">
</p>

<h1 align="center">DBNexa</h1>

<p align="center"><strong>AI-Powered Database Intelligence</strong><br>
Your Data. Your AI. Your Answers.</p>

<p align="center">
  <a href="https://github.com/P07awan/DBNexa/releases/latest"><strong>Download the latest release</strong></a> · <a href="https://dbnexa.aerixis.in">Website</a>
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

## How to run DBNexa

### 1. Install and start

**Windows: installer** (recommended)

1. Download **DBNexa-Setup.exe** and run it.
2. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**. Early builds aren't code-signed yet; see the [notes below](#early-access-notes).
3. Choose a folder (the default is fine). No administrator rights are needed.
4. Start **DBNexa** from the Start menu or the desktop shortcut.

**Windows: portable** (no installation)

Download **DBNexa-Portable.exe** and double-click it. It unpacks itself on each start, so the first window takes about 20–30 seconds to appear.

**Linux (x64)**

```bash
chmod +x DBNexa.AppImage
./DBNexa.AppImage
```

On Ubuntu 22.04 or newer, AppImages need FUSE 2: `sudo apt install libfuse2`. Without it, run `./DBNexa.AppImage --appimage-extract-and-run`.

When DBNexa is ready, the bottom of the sidebar shows **● Backend connected**.

### 2. Set up the AI

**Option A: local AI with Ollama** (private, free; your data stays on your computer)

1. Install **[Ollama](https://ollama.com/download)** and start it. DBNexa never installs Ollama or downloads models without asking you.
2. In DBNexa, open **AI Model Hub**. It should show *Connected · Ollama*.
3. Under **Download models**, choose a model:

   | Model | Download | Good for |
   | --- | --- | --- |
   | `qwen2.5-coder:1.5b` | ~1 GB | Quick start on most laptops |
   | `llama3.2:3b` | ~2 GB | Balance of speed and quality |
   | `qwen2.5-coder:7b` | ~4.7 GB | Best SQL; needs about 8 GB of free memory |

4. In **Installed models**, click the **test (flask) icon** next to the model.
5. When the test passes, click **Use … in DBNexa**.

**Option B: OpenAI or an OpenAI-compatible provider**

1. Open **Settings → Privacy & Security** and switch to **Cloud AI mode**.
2. Open **AI Model Hub → OpenAI & custom**, add your provider and API key, then click **Test model → Use this provider**.

Your API key is stored in your operating system's credential store and is never shown again. DBNexa never sends database passwords to an AI provider.

### 3. Connect a database

1. Open **Connections → Add connection**.
2. Choose **PostgreSQL**, **MySQL**, **SQL Server** or **SQLite**, then fill in host, port, database, username and password. For SQLite, pick the database file.
3. **SSL / TLS:**
   - **Disable** or **Prefer** for a database on your own computer (`localhost`).
   - **Verify full** for remote or cloud databases.
4. Click **Test connection**, then **Save**. Connections to this computer or your local network ask for your approval first.

Tip: for extra safety, connect with a **read-only database account**.

### 4. Ask your data

- **AI Chat:** ask questions in plain language, for example *"How many employees work in each department?"*, and ask follow-up questions. Each answer shows the SQL and the rows behind it.
- **SQL Workspace:** generate SQL from a question, or write SQL yourself, then run it and view the results as a table or chart. Use **Pin to dashboard** to keep a chart.
- **Analytics:** your pinned charts re-run on live data. Export results as CSV.
- **Database Explorer:** browse schemas, tables and columns.

### 5. Make changes (optional: Write mode)

DBNexa is **read-only by default**. To create databases or tables, or to insert, update or delete rows:

1. In **SQL Workspace**, turn on **Write mode** for one connection and type its name to confirm.
2. Ask, for example, *"create a database named School"*, or type the SQL yourself.
3. Check the change in the **Review change** window, then confirm. Changes that remove or overwrite data (`UPDATE`, `DELETE`, `DROP`, `TRUNCATE`) ask you to type the table or database name to confirm.

Turn Write mode off again when you're done.

### Troubleshooting

| Problem | Solution |
| --- | --- |
| *"Windows protected your PC"* | Click **More info → Run anyway** (early builds are unsigned). |
| *Backend unavailable* | Wait a moment; antivirus scanning can slow the first start. Logs are in `%APPDATA%\DBNexa\logs` (Windows) or `~/.config/DBNexa/logs` (Linux). |
| *Ollama not detected* | Install Ollama from [ollama.com](https://ollama.com) and make sure it's running, then click **Check again**. |
| Connection test fails with an SSL error | For a local database, set **SSL / TLS** to **Disable**. |
| *No secure credential store* (Linux) | Install and unlock GNOME Keyring or KWallet, then restart DBNexa. |

### Uninstall

Use **Windows Settings → Apps → DBNexa → Uninstall**. Your data is kept. To remove everything:

- Delete the `%APPDATA%\DBNexa` folder.
- Remove the `DBNexa` entries in **Credential Manager → Windows Credentials**.

## Early access notes

- **Not code-signed yet.** Windows SmartScreen may say "Windows protected your PC". Choose *More info → Run anyway* only if you downloaded DBNexa from this repository's releases.
- **Small local models** handle everyday questions well but can get complex questions wrong. DBNexa always shows the SQL and the rows behind an answer.
- **Linux:** saving passwords needs a Secret Service (GNOME Keyring or KWallet).

## Feedback

Found a problem or have an idea? Open an [issue](https://github.com/P07awan/DBNexa/issues).

---

© 2026 DBNexa. All rights reserved.
