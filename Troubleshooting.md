# Troubleshooting

---

## App won't start / crashes immediately

**Cause:** Python dependency missing or wrong version.

**Fix:**
```cmd
pip install -r requirements.txt --force-reinstall
python main.py
```

If it still fails, check the error message and verify Python 3.9+:
```cmd
python --version
```

---

## Blank screen or white window

**Cause:** pywebview failed to initialize the browser renderer.

**Fix:**
1. Make sure **Microsoft Edge WebView2** is installed (comes with Windows 11; download for Win 10 from microsoft.com)
2. Run: `pip install pywebview --upgrade`
3. Try running as Administrator

---

## "No browsers found" / dropdown is empty

**Cause:** BFP couldn't find any browser profiles in the default locations.

**Possible reasons:**
- Browser is installed in a non-standard location
- You're running as a different Windows user than the one who uses the browser
- Portable browser version

**Fix:**
- BFP looks in `%LOCALAPPDATA%\Google\Chrome\User Data\` for Chrome  
  If your Chrome is elsewhere, this version doesn't support custom paths yet

---

## History shows 0 records

**Cause:** Profile has no history, or the History SQLite file is locked by a running browser.

**Fix:**
1. **Close the browser** before scanning — SQLite files can't be read while the browser holds them open
2. BFP makes a temp copy so it should handle this, but some profiles lock aggressively
3. Try the Refresh button (top-right)

---

## Passwords show [ENCRYPTED — install pycryptodome]

**Fix:**
```cmd
pip install pycryptodome
```
Then restart BFP.

---

## Passwords show [ENCRYPTED] even with pycryptodome installed

**Cause:** The passwords belong to a different Windows user account, or a different machine.

**Explanation:** Chrome's encryption key is protected by Windows DPAPI, which is tied to your specific Windows login. You can only decrypt passwords that were saved under your own Windows account.

---

## Timeline shows no data / empty charts

**Cause:** The history module hasn't been loaded yet, or the profile has very little history.

**Fix:**
1. First load the **History** module (click it in sidebar)
2. Then click **Timeline** in the sidebar

---

## Timezone change doesn't seem to apply

**Fix:** After changing the timezone in Settings, click **✓ Save Settings**. The change applies instantly — but already-loaded data doesn't re-render automatically. Click the module name again in the sidebar to reload it with the new timezone.

---

## The app spinner never stops

**Cause:** A module is hanging on a corrupt or locked database file.

**Fix:**
1. Click the **⟳ Refresh** button (top-right corner)
2. If it still hangs, restart the app

---

## Cache Images shows nothing

**Cause:** The browser cache may be empty, or the cache folder is in a non-standard location.

**Fix:**
1. Make sure you've browsed some websites with the selected profile
2. Try switching to a different profile

---

## Export saves an empty file

**Cause:** The module hasn't been loaded yet (no data in memory).

**Fix:**
1. Load the module first (click it in the sidebar and wait for it to finish)
2. Then use the Export tab

---

## Still having issues?

📧 Email: [browserforensic.pro@gmail.com](mailto:browserforensic.pro@gmail.com)  
🐛 Open an issue: [GitHub Issues](https://github.com/browserforensicpro/BFP/issues)

When reporting a bug, please include:
- Your Windows version
- Python version (`python --version`)
- The exact error message or what you expected vs what happened
- Which browser and module you were using
