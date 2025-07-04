# ⚠️ Known Issues – Yonky v0.9.1.1

These are bugs or incomplete features identified in the current release.

---

## ❌ Version Mismatch

- **Description:** `Help > About` window shows **v2.0** instead of **v0.9.1.1**
- **Impact:** Cosmetic only
- **Fix:** Scheduled for v0.9.1.2 or v0.9.2

---

## 🧩 Scripts Not Loading from Folder

- **Issue:** Manually dropped scripts into `/scripts/` do not appear in GUI
- **Cause:** `config.json` not updated until a script is added via GUI
- **Workaround:** Use `File > Add Script` to register scripts
- **Note:** `File > Refresh` is non-functional and under investigation

---

## 🔄 Refresh Function Doesn't Work

- No errors show, but nothing updates the GUI when clicked
- Likely linked to the JSON/script loader not being called

---

### Tracking

Follow or contribute to [open issues](https://github.com/viik2k/yonky/issues)