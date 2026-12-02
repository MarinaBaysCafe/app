Status: Check data

Checked on 2 December 2026, after Phase 2.

A page that looks through the saved sales, expenses and money counts for records that do not make sense, and offers a choice for each one. The checks live in shared/js/checks.js.

Nothing is changed unless a person taps a choice. Keep it only hides that problem on this device.

No test of its own. It is only checked by the page-load test in tests-pages.js. The rules in checks.js should get unit tests.

The PIN lock is on this page. The PIN is checked on the phone only, and there are no roles yet, so every signed in staff account can do everything. That is planned for Phase 3.
