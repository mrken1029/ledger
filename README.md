# 暗金账本 Ledger

A quick, offline expense tracker for your phone, in MYR. Chinese and English.

一个手机记账工具：离线可用，以马币 RM 记账，中英双语。

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app: screens, styles and logic |
| `sw.js` | Offline cache. Makes the app open instantly and work without internet |
| `manifest.webmanifest` | App name, icon and full-screen mode for "Add to Home Screen" |
| `icons/` | App icons |

## Where your data lives

Entries are saved only on the phone, in the browser storage of this site.
Nothing is sent anywhere. Use **Settings → Export CSV** now and then as a backup,
and **Import CSV** to restore on a new phone.

记录只存在手机上，不会上传。请定期在「设置 → 导出 CSV」备份，换手机时用「导入 CSV」恢复。

## Publishing an update

1. Edit the files.
2. Open `sw.js` and bump `VERSION` (for example `ledger-v1` → `ledger-v2`).
3. Commit and push:

   ```bash
   git add .
   git commit -m "Describe the change"
   git push
   ```

4. GitHub Pages republishes in about a minute. On the phone, the app picks up
   the new version the second time you open it (the first open still uses the
   cached copy while it downloads the new one).
