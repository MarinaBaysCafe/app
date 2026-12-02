Status: Settings

Checked on 2 December 2026, after Phase 3.

Auto-print, payment methods, discounts, VAT, discount rules and the inventory units. Reset settings only touches these settings, and it has an undo.

A fresh install starts with Cash only, no discounts and no beeper or table numbers. The README still says the beeper and table default to 1 to 12, which is not true in the code. Either the README or the default should be changed.

Tested by tests-settings.js (23 checks), tests-escape.js and tests-util.js. The tests now bring their own sample settings (tests/fixtures.js).

The PIN lock is on this page. The PIN is checked on the phone only, and there are no roles yet, so every signed in staff account can do everything. That is planned for Phase 3.

The Activity log on this page now adds manager PIN to the lines a manager PIN approved.
