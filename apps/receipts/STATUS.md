Status: Receipts

Checked on 2 December 2026, after Phase 2.

Looks up past orders, reprints receipts and does refunds.

It reads the saved sales through shift-lib.js. A refund is copied to the vault like any other change to an order.

No test of its own. It is only checked by the page-load test in tests-pages.js. A test for refund and reprint is a good thing to add.

The PIN lock is on this page. The PIN is checked on the phone only, and there are no roles yet, so every signed in staff account can do everything. That is planned for Phase 3.
