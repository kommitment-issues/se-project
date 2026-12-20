# Risk Register

Campus Lost and Found · [Lab 2 risk review](PROCESS.md#risk-review)

Likelihood (L) and impact (I) run from 1 (low) to 3 (high). Score = L × I. Owners are assigned for Sprint 1 planning. Each owner watches for the warning sign and coordinates the response.

| # | Risk | Type | L | I | Score | Response | Owner | Warning sign |
|---|---|---|---|---|---|---|---|---|
| 1 | A description or photo exposes an ID or phone number. | Legal/Privacy | 3 | 3 | 9 | Mitigate — Show a warning before posting, keep proof off public pages and test hiding a sample ID listing. | Beomarc Andrew D. Cartoneros | A test listing shows a student number or face. |
| 2 | A stranger uses details from the listing to claim an item. | Technical | 2 | 3 | 6 | Mitigate — Ask for a private detail missing from the listing and restrict review to the signed-in finder who posted the item or a moderator. | Marc Restan Revilloza | A reviewer can approve a claim using only the public description. |
| 3 | Unconfirmed schedules leave core work unfinished. | Schedule | 3 | 2 | 6 | Mitigate — Confirm available sessions at planning, check progress mid-sprint and defer optional work first. | Marco Enrico Go | A selected item has no available owner or no progress by the midpoint. |
| 4 | A finder and a campus office both believe the other holds the item. | People | 2 | 3 | 6 | Mitigate — Agree who holds the item before arranging pickup and record the handover only after collection. | Maria Fatima Hanginon | A claimant receives two different pickup instructions. |
| 5 | A moderator is unavailable during a dispute. | People | 2 | 2 | 4 | Mitigate — Name a backup for each review period and pause disputed handovers until one reviewer responds. | Marco Enrico Go | A report waits more than one school day. |
| 6 | Closed listings retain private clues and photos indefinitely. | Legal/Privacy | 2 | 3 | 6 | Avoid — Use fictional data for the demo and require a tested deletion schedule before a real pilot. | Maria Fatima Hanginon | Private proof remains readable after the test deletion deadline. |
| 7 | Upload validation takes time away from posting and search. | Schedule | 2 | 2 | 4 | Mitigate — Deliver text posts first and schedule the optional upload separately. | Beomarc Andrew D. Cartoneros | Upload work starts before the text-only flow passes its checks. |
| 8 | Two confirmations overwrite the same handover. | Technical | 1 | 3 | 3 | Mitigate — Update only an unclaimed record and test two simultaneous confirmations. | Marc Restan Revilloza | Both attempts return success for one listing. |
| 9 | Bus factor — only one member can recreate the demo database. | People | 2 | 2 | 4 | Mitigate — Document setup and have a second member recreate the sample listings from a clean checkout. | Marco Enrico Go | The second member needs the original developer's local files. |
| 10 | A claimed or hidden listing still appears available in search. | Technical | 2 | 2 | 4 | Mitigate — Reuse visibility rules on browse, search and detail pages and retest after each status change. | Maria Fatima Hanginon | A hidden record appears in filtered results. |


## Risk Monitoring and Verification

### False ownership claims
- Require a distinguishing detail absent from the public listing.
- Restrict access to submitted ownership clues.
- Test claims containing incorrect information.
- Prevent duplicate handover confirmations.

### Physical custody and handover
The proposed handover procedure requires the finder or designated moderator to confirm who holds the item before arranging collection.

The listing should remain unclaimed until physical handover is completed. Disputed claims should be paused until an authorized reviewer resolves them.

The actual campus handover procedure still needs confirmation with relevant users or staff.

### Privacy verification
- Use fictional information during testing.
- Keep private ownership clues out of public listings.
- Verify that unauthorized users cannot access claims.
- Test whether hidden listings remain inaccessible through search results and direct links.

### Risk review frequency
The team will review the risk register during sprint planning and at the midpoint of each sprint.

Risk owners should report warning signs and recommend adjustments when likelihood or impact changes.
