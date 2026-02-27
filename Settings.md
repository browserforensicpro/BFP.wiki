# Settings

Access the Settings page via: **Sidebar → ⚙ Settings**

Settings are automatically saved to `%APPDATA%\BFP\settings.json` and persist across app restarts.

---

## Appearance

### Theme
- **Dark** (default) — dark background, recommended for extended use
- **Light** — white background, better for printing/screenshots

---

## Time & Format

### Time Format
- **12-hour AM/PM** (default) — e.g., `02/26/2026, 06:04 PM IST`
- **24-hour** — e.g., `26/02/2026, 18:04 IST`

### Timezone

All timestamps in the app can be displayed in your chosen timezone.

| Timezone | Offset | Region |
|----------|--------|--------|
| IST | UTC+5:30 | India (default) |
| UTC | ±0:00 | Universal / London |
| GMT | +0:00 | Greenwich |
| CET | +1:00 | Central Europe |
| EET | +2:00 | Eastern Europe |
| EST | -5:00 | US East Coast (winter) |
| EDT | -4:00 | US East Coast (summer) |
| CST | -6:00 | US Central (winter) |
| CDT | -5:00 | US Central (summer) |
| MST | -7:00 | US Mountain (winter) |
| MDT | -6:00 | US Mountain (summer) |
| PST | -8:00 | US West Coast (winter) |
| PDT | -7:00 | US West Coast (summer) |
| JST | +9:00 | Japan |
| AEST | +10:00 | Australia East |

**How to change:** Select your timezone from the dropdown → Click **✓ Save Settings**. Change applies immediately.

---

## Behaviour

### Auto-Refresh
When enabled, BFP automatically loads the History module whenever you switch browser profiles.

- **Default:** Off
- **Tip:** Turn on if you frequently switch between profiles

### Data Retention (days)
Limits how many days of history BFP loads.

- **0** = load everything (may be slow for years-old profiles)
- **30** = only load last 30 days of history (default)
- **365** = load last year

### Log Level
Controls Python logging verbosity (for debugging/development):
- `INFO` — normal operation messages
- `DEBUG` — verbose, shows all SQL queries and file operations
- `WARNING` — only show warnings and errors
- `ERROR` — only show errors

---

## Saving & Resetting

- **✓ Save Settings** — saves all current settings instantly (no app restart needed)
- **↺ Reset Defaults** — reverts everything back to factory defaults
