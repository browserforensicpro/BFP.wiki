# Module Reference

This page describes every module available in BFP's sidebar.

---

## How to use a module

1. Select a **Browser** and **Profile** at the top of the app
2. Click any module name in the left sidebar
3. BFP loads the data — a spinner shows while loading
4. Use the **Search** box (top-right) to filter rows
5. Click any **URL** or **Title** cell to copy its value
6. Use the **Export** tab to save the data

---

## ARTIFACTS

### 🌐 History

Displays every URL ever visited in the browser.

**What you'll see:**

| Column | Description |
|--------|-------------|
| URL | The full web address visited |
| Title | Page title at time of visit |
| Visit Count | How many times this exact URL was visited |
| Last Visit | Date and time of most recent visit (in your configured timezone) |
| Typed Count | Number of times the URL was typed directly into the address bar |
| Hidden | Whether Chrome marked it as hidden from history |

**Tabs available:**
- **Data Table** — paginated table of all history rows (300 per page)
- **Timeline** — hourly/daily charts + top domains + top pages
- **Session** — session data associated with history
- **Summary** — statistics (total visits, unique domains, date range)
- **Export** — save to CSV / JSON / HTML

**Tips:**
- History is sorted by most recent visit first
- Each row represents one **unique URL** — visit count shows how many times it was accessed
- Use the Timeline tab for a visual map of when the user was most active

---

### ⬇ Downloads

All files the browser has downloaded.

| Column | Description |
|--------|-------------|
| Filename / Target Path | Where the file was saved locally |
| URL | Where the file was downloaded from |
| State | Complete / In Progress / Cancelled / Interrupted |
| Size | File size (formatted as KB/MB/GB) |
| Start Time | When the download began |
| End Time | When the download completed |
| MIME Type | File content type |
| Danger Type | Chrome's safety classification (safe / dangerous / etc.) |

**Tip:** Use the [Download Risk Scanner](Forensic-Tools#download-risk-scanner) to automatically flag suspicious files.

---

### 🍪 Cookies

All cookies stored by the browser.

| Column | Description |
|--------|-------------|
| Name | Cookie name |
| Host / Domain | Website that set the cookie |
| Path | URL path the cookie applies to |
| Value | Cookie value (may be encrypted) |
| Created | When the cookie was first set |
| Expires | When the cookie expires (or "Session" if no expiry) |
| Secure | Whether the cookie is HTTPS-only |
| HttpOnly | Whether JavaScript can access the cookie |
| SameSite | Cross-site cookie policy |

**Tip:** Use the [Active Sessions](Forensic-Tools#active-sessions) module to filter cookies to only session/auth tokens.

---

### 🔖 Bookmarks

Saved bookmarks (Chromium browsers only).

| Column | Description |
|--------|-------------|
| Name | Bookmark title |
| URL | Bookmarked address |
| Date Added | When it was bookmarked |
| Folder | Which bookmark folder it's in |
| Type | URL or Folder |

---

### 🔑 Saved Logins

Usernames and passwords saved by the browser's password manager.

| Column | Description |
|--------|-------------|
| Origin URL | The website the login belongs to |
| Action URL | The form submission URL |
| Username | Saved username / email |
| Password | Decrypted password (see note) |
| Date Created | When the login was first saved |
| Date Last Used | When it was last used to sign in |
| Times Used | How many times auto-filled |

> **Chrome/Edge/Brave:** Passwords are decrypted using Windows DPAPI + AES-256-GCM.  
> **Firefox:** Shows `[ENCRYPTED]` — Firefox uses a separate NSS key database.  
> See the [Password Decryption](Password-Decryption) page for full details.

---

### 📝 Form History

Autofill data saved by the browser — text typed into web forms.

| Column | Description |
|--------|-------------|
| Field Name | The HTML field name (e.g., `email`, `name`, `address`) |
| Value | What was typed/saved |
| Count | How many times this value was used |
| Date Created | When first saved |
| Date Last Used | When last used |
| Type | Text Field or Address Profile |

---

## ANALYSIS

### 🔍 Search Terms

Search queries extracted from the browser history by parsing Google, Bing, YouTube, DuckDuckGo URLs.

| Column | Description |
|--------|-------------|
| Query | The search term |
| Engine | Which search engine was used |
| URL | Full search URL |
| Date | When the search was performed |

---

### 🖼️ Thumbnails

Session thumbnail image files stored by the browser (used for the new tab page preview grid).

---

### 📋 Sessions

Browser session files — what tabs/windows were open at last close.

| Column | Description |
|--------|-------------|
| File | Session filename (Current Session, Last Session, etc.) |
| Size | File size |
| Modified | Last modification time |
| Windows | Number of browser windows |
| Tabs | Number of open tabs |
| Format | SNSS (Chromium binary) or LZ4 JSON (Firefox) |
| Note | Summary / recovered URLs |

---

### 🗄️ Cache Files

Lists all files in the browser's disk cache.

| Column | Description |
|--------|-------------|
| Filename | Cache entry filename |
| Size | File size (KB/MB) |
| Last Modified | When the cache file was last written |
| Path | Full path on disk |

**Clear Cache options** (at top of pane):
- **Least Used** — removes low-priority/small files
- **Older Than 30 Days** — removes stale cache entries
- **⚠ Delete All** — wipes everything (requires confirmation)

---

## ADVANCED

### ⚙ Site Settings

Browser permissions stored per website (notifications, camera access, location, etc.)

---

### 💾 Site Storage

LocalStorage and IndexedDB databases — websites' client-side stored data.

| Column | Description |
|--------|-------------|
| Type | Local Storage or IndexedDB |
| Origin | Website that owns the data |
| Key | Storage key or filename |
| Value | Storage type description |
| Size | Data size (B / KB / MB) |

---

### 🗑️ Deleted / WAL

SQLite WAL (Write-Ahead Log) inspection — may contain recently deleted rows from browser databases that haven't been checkpointed yet.

---

### 📅 Timeline

Visual activity analysis:

- **Hourly Chart** — bar chart showing which hours of the day the user browses most
- **Daily Chart** — line chart of daily visit totals over 30 days
- **Top Domains** — list of most-visited websites by total visit count
- **Top Pages** — individual pages ranked by visit count

Data is built from all individual visit timestamps (not just last visit), giving an accurate picture of browsing patterns.

---

### 🕵️ Incognito Detect

Looks for forensic artifacts that suggest private/incognito browsing was used:

- Gaps in history (timestamps without corresponding records)
- Missing thumbnails for time periods with known browsing activity
- Session file anomalies
- Cache inconsistencies

**Important:** This does NOT recover incognito URLs — it only detects that private browsing *may have occurred*.

---

### 🖼️ Cache Images

A visual gallery of images extracted from the browser's cache. Useful for seeing what images a user viewed without having to scroll through raw cache files.

- Click any thumbnail to view it full size
- Images are extracted directly from cache — no downloads required

---

## FORENSIC TOOLS

See the [Forensic Tools](Forensic-Tools) page for:
- 🔎 Global Search
- ⚠️ Download Risk Scanner  
- 🔐 Active Sessions
