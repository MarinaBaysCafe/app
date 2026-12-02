Status: shared code

Checked on 2 December 2026, after Phase 3.

This folder holds the code and styles every app uses. There is no build step. Each page loads the files it needs with script tags, and sw.js lists them so the app works offline.

Main files. shift-lib.js keeps the sales and shifts and builds each sale. money.js does money in whole centavos and is used by the Charge screen. vault.js is new in Phase 2 and keeps a second copy of every order in IndexedDB. app-data.js holds the menu and inventory. cloud.js does the Firebase sync, one document per order. backup.js does backup and restore. security.js is the PIN lock. printer.js and receipt-logo.js do receipts. storage-guard.js and quota.js warn when storage gets full. checks.js is the data checks. pos-config.js holds the POS settings. The css folder has app.css, brand.css and wide.css.

Phase 1 changed r2 in shift-lib.js and daily-inv.js so half centavos round up, and the sale total is added in whole centavos. Phase 2 added vault.js and the hooks in shift-lib.js (vaultSync, vaultGone and restoreOrders).

Tests: tests-money.js, tests-shift.js, tests-vault.js, tests-merge.js, tests-storage.js, tests-backup.js, tests-sync.js, tests-printer.js and tests-util.js. Not directly tested yet: security.js, checks.js and inv-log.js.

Phase 2b added a storage forecast in storage-guard.js (MBStorage.forecast and forecastText). It reads the size of one order and the orders per day over the last 14 days, and says about how many days of room are left. The 70 percent warning now includes it.

Still open: live sales are still kept in localStorage (the vault is only a safety copy), so the 5 MB limit still applies to the normal data. I did not build the archive that removes old orders from live storage. Cloud sync reads an order that is missing on a phone as deleted and deletes it for everyone, so removing old orders needs a change in cloud.js first. Roles and encryption are Phase 3.

Phase 3 changed security.js (manager PIN: hasManager, verifyManager, setManagerPin, removeManagerPin), guard.js (needsManager, and the ask box uses the manager PIN for refund, delete, correct and manual discount) and backup.js (encrypt, decrypt, isEncrypted, saveLocked). New tests: tests-security.js, tests-lockedbackup.js and tests-rules.js, and the backup tests grew by 6.
