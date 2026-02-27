# Installation Guide

## System Requirements

| Requirement | Minimum |
|-------------|---------|
| **OS** | Windows 10 / Windows 11 (64-bit) |
| **Python** | 3.9 or higher |
| **RAM** | 4 GB (8 GB recommended for large profiles) |
| **Storage** | 100 MB free space |
| **Display** | 1366×768 minimum (1920×1080 recommended) |

---

## Option A — Run from Source (Recommended for developers)

### 1. Install Python

Download Python 3.9+ from [python.org](https://www.python.org/downloads/).  
During installation, check **"Add Python to PATH"**.

Verify:
```cmd
python --version
```

### 2. Download BFP

**Option 1 — Download ZIP:**
1. Go to https://github.com/browserforensicpro/BFP
2. Click **Code → Download ZIP**
3. Extract to a folder (e.g., `C:\BFP`)

**Option 2 — Git clone:**
```cmd
git clone https://github.com/browserforensicpro/BFP
cd BFP
```

### 3. Install dependencies

```cmd
cd BFP_WEB
pip install -r requirements.txt
```

If you want password decryption (Chrome/Edge/Brave):
```cmd
pip install pycryptodome
```

### 4. Run

```cmd
python main.py
```

---

## Option B — Run the pre-built EXE

> A pre-built `.exe` is available in the [Releases](https://github.com/browserforensicpro/BFP/releases) section.

1. Download `BrowserForensicsPro_v1.0.zip` from Releases
2. Extract anywhere (e.g., Desktop)
3. Double-click `BrowserForensicsPro.exe`

No Python installation required.

---

## Upgrading

To update to a newer version:

```cmd
git pull origin main
pip install -r requirements.txt --upgrade
```

---

## Uninstalling

BFP doesn't install anything into the Windows registry or system folders. To uninstall:

1. Delete the `BFP_WEB` folder (or wherever you extracted it)
2. Optionally delete settings: `%APPDATA%\BFP\`
3. Optionally delete logs/feedback: `%TEMP%\BFP\`

---

## Next Steps

- [Running BFP for the first time](Module-Reference)
- [Understanding the Settings](Settings)
