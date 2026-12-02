Status: Shift

Checked on 2 December 2026, after Phase 2.

Opens and closes a shift, shows the open shift with its sales so far, and keeps the history of closed shifts. Closing asks for the actual cash and prints a report with expected cash, the difference, sales, discounts, refunds, cash and e-wallet. A closed shift can be printed, shown in the Calendar or deleted (it asks twice).

Shift reports round to the centavo with the fixed r2 (half up). Deleting a shift also marks its orders as deleted in the vault, so they are never put back by mistake.

Tested by tests-shift.js (24 checks, including rounding), tests-datasafety.js, tests-escape.js and tests-legacy.js.

The PIN lock is on this page. The PIN is checked on the phone only, and there are no roles yet, so every signed in staff account can do everything. That is planned for Phase 3.
