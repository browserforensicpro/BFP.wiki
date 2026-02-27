# Password Decryption

Browser Forensics Pro can decrypt saved passwords from **Chrome, Edge, and Brave** on Windows.

---

## How Chrome Password Encryption Works

Since Chrome 80 (2020), saved passwords are encrypted using **AES-256-GCM**:

1. Chrome generates a random 32-byte AES key when it's first installed
2. This key is stored in `%LOCALAPPDATA%\Google\Chrome\User Data\Local State` 
3. The key itself is encrypted using **Windows DPAPI** (Data Protection API)
4. DPAPI ties the encryption to your Windows user account — only *you* can decrypt it
5. Each password is then encrypted with: `v10` + 12-byte nonce + AES-GCM ciphertext + 16-byte auth tag

---

## How BFP Decrypts Passwords

```
Local State file
      ↓
Extract base64 key (DPAPI-encrypted)
      ↓
Strip "DPAPI" prefix (5 bytes)
      ↓
Call CryptUnprotectData (Windows API) → 32-byte AES key
      ↓
For each password in LoginData.sqlite:
  Strip "v10" prefix → nonce (12 bytes) + ciphertext + tag (16 bytes)
  AES-256-GCM decrypt → plaintext password
```

---

## Requirements

```cmd
pip install pycryptodome
```

If not installed: passwords show as `[ENCRYPTED — install pycryptodome]`

---

## Limitations

| Scenario | Result |
|----------|--------|
| Same Windows user, same machine | ✅ Full decryption |
| Different Windows user account | ❌ DPAPI will fail |
| Copied profile from another machine | ❌ DPAPI will fail |
| Chrome < 80 (legacy DPAPI) | ✅ Decrypted via raw DPAPI |
| Firefox passwords | ❌ Uses NSS/key4.db (not supported) |
| Profile with Master Password (Firefox) | ❌ Not supported |

---

## Security Note

Decrypted passwords are displayed in the app for forensic analysis purposes. They are **never saved to disk** by BFP (only the original encrypted values exist in the browser's database). Close BFP when you're done to clear them from memory.
