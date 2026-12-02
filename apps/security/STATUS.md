Status: Security

Checked on 2 December 2026, after Phase 3.

Set, change and reset the lock PIN. The PIN is kept as a salted PBKDF2 hash with a lockout after wrong tries, and there is a recovery code. New in Phase 3: a Manager PIN. It is a second PIN that only the manager knows. When it is set, refund, delete, correct and manual discount ask for it, so a cashier who knows the lock PIN cannot approve them. Setting it needs the lock PIN. Changing it needs the current manager PIN. It must be different from the lock PIN. It can be turned off with the manager PIN or with the recovery code, which the owner keeps. The Activity log in Settings marks every line that a manager PIN approved. With no manager PIN set, nothing changes: those actions use the lock PIN as before.

The lock still works on the phone only. If someone clears the browser data, the PINs are gone. A lost phone still gives access to the saved sales and costs, because the data in the browser is not encrypted. The page now says this plainly.

Tested by tests-security.js (37 checks): PIN and manager PIN rules, nothing stored in plain text, the approval box, the activity log mark, and the Security page buttons. The lock screen itself (the number pad) has no test yet.

Still to do: encryption of the data on the device was not built. Every app and the cloud sync read localStorage directly, so encrypting it would need a new async data layer first.
