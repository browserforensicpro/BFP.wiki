# Changelog

---

## v1.0.0 — February 2026

### Initial Release 🎉

**Core Features:**
- Multi-browser support: Chrome, Edge, Brave, Firefox
- 14 artifact modules: History, Downloads, Cookies, Bookmarks, Saved Logins, Form History, Search Terms, Thumbnails, Sessions, Cache Files, Site Settings, Site Storage, Deleted/WAL, Cache Images
- Read-only mode — never modifies browser files
- Timeline with hourly/daily activity charts
- Incognito detection
- Export to CSV, JSON, HTML

**Forensic Tools:**
- Global Search across all modules
- Download Risk Scanner (HIGH/MEDIUM/LOW risk classification)
- Active Sessions tracker with expiry status

**Password Decryption:**
- Chrome 80+ AES-256-GCM decryption via Windows DPAPI
- Legacy Chrome DPAPI decryption
- Requires `pycryptodome`

**Settings:**
- Configurable timezone (IST, UTC, PST, JST, and 11+ more)
- 12-hour / 24-hour time format
- Dark / Light theme
- Instant settings save (no reload)

**Bug Fixes:**
- History deduplication — each unique URL shown exactly once
- Timeline domain/page names display correctly
- Bytes → human-readable sizes (KB/MB/GB) in Sessions and Site Storage
- Timestamps correctly converted to configured timezone in all modules

---

## Reporting Issues

Found a bug or have a feature request?  
Open an issue at: https://github.com/browserforensicpro/BFP/issues
