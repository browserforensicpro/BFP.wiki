# Forensic Tools

The Forensic Tools section provides advanced analysis capabilities beyond raw data extraction.

---

## 🔎 Global Search

Search a single keyword or phrase across **all modules simultaneously** — history, cookies, downloads, logins, bookmarks, search terms, form history, and site storage.

### How to use

1. Sidebar → **Forensic Tools → Global Search**
2. Type a keyword in the search box (e.g., `paypal`, `gmail.com`, `192.168.1`)
3. Click **🔎 Search All**

### Results

Results are color-coded by module. The summary bar shows:
- Total matches found
- Breakdown by module (e.g., "History: 142, Cookies: 23, Logins: 3")

### Use cases

| Keyword | What you're investigating |
|---------|--------------------------|
| `paypal` | All activity related to PayPal |
| `192.168` | Any access to local network addresses |
| An email address | Accounts associated with that address |
| A person's name | Form data, history titles, bookmarks |
| A domain name | All cookies, logins, history for that site |

---

## ⚠️ Download Risk Scanner

Automatically analyzes the browser's download history for suspicious or potentially dangerous files.

### How to use

1. Sidebar → **Forensic Tools → Download Risk Scan**
2. Click **🔍 Scan Downloads**

### Risk Levels

#### HIGH RISK — Executable files
Files with these extensions are flagged HIGH:
`.exe` `.bat` `.cmd` `.ps1` `.vbs` `.wsf` `.scr` `.pif` `.com` `.dll` `.msi`

#### MEDIUM RISK — Suspicious filenames
Files whose name contains any of these keywords:
`crack`, `keygen`, `hack`, `patch`, `serial`, `license`, `free`, `setup`, `install`, `loader`, `bypass`, `cheat`, `exploit`, `payload`

#### LOW RISK — Script files & incomplete downloads
- Script types: `.js`, `.jar`, `.apk`, `.dmg`, `.sh`, `.run`
- Cancelled or interrupted downloads
- Files Chrome flagged as potentially dangerous

### Reading results

Each result shows:
- **Risk level badge** (RED = High, YELLOW = Medium, BLUE = Low)
- **Filename** — the file that was downloaded
- **Reason** — why it was flagged
- **Source URL** — where it was downloaded from
- **State** — Complete / Cancelled / Interrupted
- **Timestamp** — when the download occurred

---

## 🔐 Active Sessions

Scans the browser's cookies for **session tokens and authentication cookies** — the cookies that keep you logged in to websites.

### How to use

1. Sidebar → **Forensic Tools → Active Sessions**
2. Click **🔍 Scan Sessions**

### Session Categories

| Category | Description | Badge Color |
|----------|-------------|-------------|
| **Active** | Auth cookie valid for 7+ more days | 🟢 Green |
| **Expiring Soon** | Expires within 7 days | 🟡 Yellow |
| **Expired** | Expiry date has already passed | ⚫ Gray |
| **Permanent** | No expiry set — lives until browser clears cookies | 🔵 Blue |

### What counts as a session cookie?

BFP looks for cookies whose **name** contains any of these patterns (case-insensitive):
`session`, `token`, `auth`, `jwt`, `access`, `refresh`, `phpsessid`, `jsessionid`, `csrf`, `login`, `bearer`, `sid`

### Use cases

- Identify websites where the user is **currently logged in**
- Check if any long-lived tokens are present (security audit)
- Find JWT tokens or API keys stored as cookies
- Determine which web services were being actively used
