# ⚙️ config.json Reference

`config.json` is the file Yonky uses to store script metadata and UI preferences.

---

## 🧾 Example Structure

```json
{
  "scripts": [
    {
      "name": "Example Script",
      "description": "Sample PowerShell automation",
      "filename": "example.ps1",
      "timestamp": true
    }
  ],
  "recent_scripts": [],
  "auto_scroll": true,
  "show_timestamps": false,
  "execution_policy": "Bypass"
}
