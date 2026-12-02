Status: Backup and reset

Checked on 2 December 2026, after Phase 3.

Saves a backup of everything in one file, restores from a backup (with an undo), and sets chosen data back to zero. New in Phase 2: the Safety copy section. It shows how many orders the vault holds and how many of them are missing from the normal saved data. You can put the missing ones back or download the safety copy as a file.

The stats list now has a Room left for orders row. It says about how many days of orders fit in the rest of the storage at the current pace. It shows nothing until there are enough orders to tell.

Set to zero also empties the vault when Sales and shifts is ticked. If it did not, the old orders would show up as missing. Orders that were deleted on purpose are never put back.

Tested by tests-datasafety.js and tests-backup.js. The vault itself is tested in tests-vault.js. The Safety copy buttons on the page are not driven by a page test yet, because jsdom has no IndexedDB.

The backup file is not encrypted. Encryption of backups and of the data on the device is planned for Phase 3.

New in Phase 3: locked backups. A password box sits above the backup button. With a password (6 or more characters) the file is locked with AES-GCM 256, using a key made from the password with PBKDF2 (250000 rounds, new salt each time). The file name ends in -locked.json and shows no sales or keys. To restore a locked file, type its password in the same box, then choose the file. A wrong password or a changed file is refused and nothing is changed. If the password is lost, nobody can open the file. The safety copy download is still a plain file. Tested by tests-lockedbackup.js (13 checks) and tests-backup.js.
