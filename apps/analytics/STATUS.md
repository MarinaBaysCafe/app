Status: Analytics

Checked on 2 December 2026, after Phase 2.

Shows sales totals broken down by item, type of order (dine in or take out) and employee, built from the saved sales. It loads money.js and shift-lib.js.

It rebuilds its numbers from the sales list each time the data changes. This is fine now, but it will get slow with years of orders. Phase 2b (archive) will give it monthly summaries to read instead.

No test of its own. It is only checked by the page-load test in tests-pages.js. Totals would be worth checking against the shift reports.

The PIN lock is on this page. The PIN is checked on the phone only, and there are no roles yet, so every signed in staff account can do everything. That is planned for Phase 3.
