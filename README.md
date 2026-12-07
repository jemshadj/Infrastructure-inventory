# 🛰️ Infrastructure Inventory

> **Infra Command Center**: an offline, single-file web app to track servers, firewall access, SSL expiry, contacts, tasks and notes.

A single-file, offline web app for infrastructure admins to keep track of servers, firewall access, SSL expiry, contacts, work reminders and reference notes, all in one place.

There is **no backend, no build step and no dependencies**. Open `index.html` in a browser and it works. All data stays in your own browser.

## Features

| Section | What it does |
|---|---|
| 📊 **Dashboard** | Status banner, stat tiles, expiry timeline with progress bars, work reminders, environment donut chart, software mix, this month's highlights, quick-add buttons, "draft mail to IT", daily calendar reminders (.ics) |
| 🖥️ **Servers** | Grouped by environment: IP, data center, OS, VM/physical, software type, storage, DBA contact |
| 🧩 **Apps & Ports** | Which app runs on which server and port (add apps as name + port) |
| 🔥 **Firewall Access** | Source ➜ destination, port, granted/expiry dates, ticket, quick expiry buttons, **history** with a "reuse" button |
| 🔐 **SSL Certificates** | Expiry tracker with colour badges |
| 👥 **Contacts** | Officers, staff and vendors with primary and alternative emails and mobile numbers |
| ✅ **Tasks & Reminders** | Title, description, due date, priority, status, reminder on/off switch |
| 🗓️ **Monthly Highlights** | Key points per month (5 by default, add more), month picker, reorder points with ▲ ▼ buttons or drag and drop |
| ⚡ **Quick Notes** | Title, content and notes in a table |
| 🧪 **Test Accounts** | Usernames by role for local/test systems |
| 📒 **Notes & Commands** | Command snippets grouped by your own categories |
| 📁 **Important Files** | Upload certificates, diagrams and documents (encrypted in the browser) |

Every section can be exported to **CSV** and to **PDF** (uses your browser's print engine: choose *Save as PDF*; passwords are never included). The ☰ button hides or shows the side menu (it opens as a slide-out menu on small screens). Press `/` to jump to search.

Also: 8 colour themes, optional background images, profile photo and greeting, grammar/wording helper (offline rules plus a "Improve with Claude" shortcut), CSV export, encrypted backup and restore.

## Quick start

1. Download or clone this repository:
   ```bash
   git clone https://github.com/jemshadj/Infrastructure-inventory.git
   ```
2. Open `index.html` in Chrome, Edge or Firefox.
3. Enter your name. A password is optional and can be switched on or off any time in **Settings**.

Keep the file in one permanent folder. Some browsers store data per file location.

### Optional: host it on GitHub Pages

In your repository go to **Settings ➜ Pages**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then save. The app will be available at `https://jemshadj.github.io/Infrastructure-inventory/`. Your data is still stored only in each visitor's own browser, never in the repository. Note that Pages sites are public unless your plan supports private Pages.

Data saved from `file://` and from a Pages URL are separate. To move between them use **⬇️ Backup** and **⬆️ Import**.

## Where your data lives

By default everything is kept in the browser's own storage on your computer:

- `localStorage`: your records (`infra_vault_v2` when password-protected, `infra_plain_v3` when not) and theme/name preferences (`infra_prefs`).
- `IndexedDB` database `infra_files`: uploaded files, always encrypted.

**Or choose a folder.** In **Settings ➜ Where your data is stored ➜ Choose folder** (Chrome, Edge, Brave and Opera) the app saves to a folder you pick instead:

- `infra-data.json`: all your records (encrypted if the password lock is on).
- `files/`: uploaded files, each stored encrypted as `<id>.bin`.

Your existing data is moved into the folder and removed from the browser. You can change the folder or move back to the browser at any time. After restarting the browser, the browser may ask you to click **Allow access** once to reopen the folder. Create a dedicated folder (for example `InfraData`) because browsers refuse to open system folders such as Documents or Downloads directly. Firefox and Safari cannot save to a chosen folder; use **Backup** there.

Nothing is sent over the network. Clearing site data, using a private window or switching browser profile hides browser-stored data, so take backups regularly. Folder-stored data is not affected by clearing site data.

## Security notes

- With the password lock on, data is encrypted in the browser using AES-GCM with a key derived from your password (PBKDF2-SHA256, 200,000 iterations). Uploaded files are encrypted with a random key that is stored inside your encrypted data.
- **A forgotten password cannot be recovered.** Keep a backup.
- With the lock off, data is stored unencrypted in the browser, and backups are plain JSON.
- Use only dummy or test credentials in **Test Accounts**.
- Backups contain your records but **not** the uploaded files. With a data folder, copy the whole folder to back up everything.
- This is client-side protection for casual access. It does not replace disk encryption or a managed password vault.

## Calendar reminders

**📅 Calendar reminders** exports an `.ics` file with a reminder at 9:00 every day, from "Warn before expiry (days)" before each firewall/SSL date up to the date itself. Import it into its own calendar so re-importing updates the entries.

## Development

It is one self-contained HTML file with inline CSS and JavaScript. Edit `index.html` and refresh the browser. There is nothing to install or build.

## No data in this repository

This repository contains only the application code. It holds no real servers, IP addresses, contacts, credentials or files. The optional **Load sample data** button uses made-up placeholder values (for example `10.0.1.11`, `web-01`).

## Privacy when contributing

Never commit exports or backups from your own use (`infra-backup-*.json`, `*.csv`, `*.ics`) or certificates and keys. The included `.gitignore` blocks the common ones.

## License

MIT. See [LICENSE](LICENSE).
