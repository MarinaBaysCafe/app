Status: Sync

Checked on 2 December 2026, after Phase 3.

Sign in with Google and see the cloud sync status. Orders sync as one Firestore document per order, so two phones do not overwrite each other's orders.

firestore.rules was rewritten in Phase 3 with roles. Owners are the emails listed in owners(), and the example owner@gmail.com must be replaced. Other people are added in the Firestore Data tab as a document in a collection named staff, with the person's lowercase email as the document ID and a role field of manager or cashier. A manager can read and write everything and publish the public menu. A cashier can read everything and write only sales, shifts, money counts, daily stock, stock log, inventory and expenses. Removing the staff document cuts that person off. A staff1@gmail.com style account that worked before now needs a staff document.

The rules cannot see inside an order, so refunds and deletes are protected by the Manager PIN on the device, not by the cloud. The rules were checked by tests-rules.js (18 checks on brackets, names, and that the lists match the app). They were not run in the Firebase emulator, because it needs a download that this environment blocks. Before publishing, try them in the Rules Playground, and sign in with a cashier account on a second phone to make sure syncing still works there.

The app screens do not show the signed in role yet.
