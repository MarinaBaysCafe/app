Status: Point of sale

Checked on 2 December 2026, after Phase 2.

This is the cashier screen. It takes the order, charges it, prints the receipt and saves the sale. It has dine in and take out, add-ons, PWD and Senior discounts, VAT, split payment with cash and e-wallet, the beeper and table pop-up, held orders you can resume, search and the day's orders. Folder files: index.html, charge.js (the Charge sheet) and barcodes.js.

POS update added on 2 December 2026 (from MBC-TESTING-2-main-pos-update.zip): one tidy toolbar for search, section and the Drawer, Held and Orders buttons, buttons instead of links in the top bar, tap an order line to edit it, and a big Change box on the Charge sheet and on the done screen (it turns red when the amount is short). The matching POS rules in shared/css/wide.css came with it. The vault script tag was put back in index.html after the copy. No test checks the edit-line or the Change box yet.

Money in the Charge screen is worked out in whole centavos through money.js, and the sale total is added up in centavos too. Every saved sale is also copied to the vault (the IndexedDB safety copy). If the browser storage is full, the sale is still refused as before, but the vault keeps it so it can be put back from the Data page.

Tested by tests-charge.js (75 checks), tests-perf.js, tests-datasafety.js, tests-escape.js, tests-legacy.js and tests-sw.js. The page also loads in tests-pages.js.

Still to do: speed with a very large sales list (Phase 4), a daily close lock (Phase 4), and the roles in Phase 3. After Phase 2b, old orders will move out of the live data into the archive.
