Status: Marina Bay's Cafe app (test build)

Checked on 2 December 2026, after Phase 3.

Goal for this work: security, accuracy, POS changes and data handling, designed as if for a cafe as big as Starbucks, using only what is available now (plain HTML and JavaScript, Firebase, no build step). The work is done in four phases and stops after each one.

Phase 1 is done. Rounding to the centavo is exact and the sale total is added in whole centavos. The four old tests were fixed with sample data.

Phase 2 is done in a safe form. Every order is also copied to a safety vault in IndexedDB. The Data page shows it and can put back missing orders or download them. A storage forecast tells you about how many days of orders fit in the room left. The live sales are still in localStorage. I did not build the archive that removes old orders from live storage. Cloud sync treats an order missing on a phone as deleted and deletes it for everyone, so that archive needs a change in cloud.js first. That is a separate piece of work.

Phase 3 is done, except for encryption of the data on the device. There is now a Manager PIN for refund, delete, correct and manual discount. Backups can be locked with a password. firestore.rules has owner, manager and cashier roles. I did not encrypt the data kept in the browser, because every app and the cloud sync read it directly, so it needs a new data layer first. The cloud rules could not be run in the emulator here, so they need a test in the Firebase Rules Playground before they are published.

Phase 4 is not started. It covers speed with a very large sales list, a daily close lock and branch support if you need it. Held orders and resume already exist in the POS.

The new POS screens (toolbar, edit order line, big Change box) were added from the POS update zip. The menu, business details, starting settings and inventory in that zip were not copied on purpose. The owner wants a clean slate and will enter those by hand.

Each app folder has its own STATUS.md. The shared code and the tests have one too. All 23 test files pass.

Open questions for the owner: one cafe or several branches, and the real owner and staff emails for firestore.rules.
