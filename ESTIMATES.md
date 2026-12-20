# Estimates

Reference item: [#14](https://github.com/kommitment-issues/se-project/issues/14) Open a listing from the results = 2 points

## Planning poker

Vote order: Beomarc, Marco, Maria, Marc.

| Item | First votes | Final | What the discussion uncovered |
|---|---|:---:|---|
| [B01](https://github.com/kommitment-issues/se-project/issues/12) · Post a found item | 1,&nbsp;5,&nbsp;2,&nbsp;5 | 3 | Higher votes counted required-field checks, the privacy reminder, and saving to the database; the lowest vote saw it as a basic form. |
| [B02](https://github.com/kommitment-issues/se-project/issues/13) · Browse recent listings | 1,&nbsp;5,&nbsp;2,&nbsp;2 | 3 | The highest vote included first-sprint PHP and SQLite setup plus hidden-item filtering; lower votes saw one sorted query and an empty message. |
| [B03](https://github.com/kommitment-issues/se-project/issues/14) · Open a listing from the results | 2,&nbsp;2,&nbsp;2,&nbsp;2 | 2 | Reference item: displays one visible listing, hides private details, and blocks direct links to hidden items. |
| [B04](https://github.com/kommitment-issues/se-project/issues/15) · Report a lost item | 1,&nbsp;5,&nbsp;3,&nbsp;5 | 3 | Higher votes counted the preview-and-edit step before posting; the lowest vote expected reuse of the found-item form. |
| [B05](https://github.com/kommitment-issues/se-project/issues/16) · Search listing descriptions | 2,&nbsp;5,&nbsp;3,&nbsp;3 | 3 | The highest vote counted testing letter-case differences, empty results, and clearing search while keeping hidden items excluded. |
| [B06](https://github.com/kommitment-issues/se-project/issues/17) · Filter by category and status | 2,&nbsp;5,&nbsp;5,&nbsp;3 | 3 | Higher votes counted combining category, status, and keyword filters while keeping the keyword when filters are cleared. |
| [B07](https://github.com/kommitment-issues/se-project/issues/18) · Send a private ownership clue | 3,&nbsp;5,&nbsp;3,&nbsp;5 | 5 | Higher votes focused on keeping clues private and rejecting empty clues or claims on closed listings. |
| [B08](https://github.com/kommitment-issues/se-project/issues/19) · Review a pending claim | 2,&nbsp;5,&nbsp;5,&nbsp;5 | 5 | Three members voted 5 because only the responsible finder or a moderator can review clues and the item stays unclaimed until handover. |
| [B09](https://github.com/kommitment-issues/se-project/issues/20) · Confirm the item was returned | 1,&nbsp;5,&nbsp;2,&nbsp;3 | 3 | The highest vote flagged blocking duplicate confirmations and new claims; others saw a simple status change to Claimed. |
| [B10](https://github.com/kommitment-issues/se-project/issues/21) · Flag an unsafe listing | 5,&nbsp;5,&nbsp;3,&nbsp;3 | 5 | Higher votes added extra testing time so reporter names and reasons never appear on public pages. |
| [B11](https://github.com/kommitment-issues/se-project/issues/22) · Hide a reported listing | 3,&nbsp;5,&nbsp;2,&nbsp;5 | 5 | Higher votes noted moderator-only permissions and hiding items across browse, search, and direct links. After the AI comparison, the team raised the final from 3 to 5 because hiding also blocks direct links and photos behind moderator checks. |
| [B12](https://github.com/kommitment-issues/se-project/issues/23) · Attach an optional item photo | 1,&nbsp;5,&nbsp;5,&nbsp;5 | 5 | Three members voted 5 for JPEG/PNG type checks, the 2 MB limit, and photo preview/remove; the lowest vote treated it as a simple file input. |

## AI comparison

We compared our team estimates against Claude using the same twelve [backlog items](BACKLOG.md) and the `#14` two-point reference.

| Item | Team | AI | Who is closer, and why? |
|---|---:|---:|---|
| [B01](https://github.com/kommitment-issues/se-project/issues/12) | 3 | 3 | Tie — Both counted sign-in, the privacy reminder, required-field errors, and saving to the database. |
| [B02](https://github.com/kommitment-issues/se-project/issues/13) | 3 | 2 | Team — The AI saw one sorted query, while our team counted first-sprint PHP and SQLite setup, hidden-item filtering, and empty-state checks. |
| [B03](https://github.com/kommitment-issues/se-project/issues/14) | 2 | 2 | Tie — Shared 2-point reference item. |
| [B04](https://github.com/kommitment-issues/se-project/issues/15) | 3 | 3 | Tie — Both balanced reusing the `B01` form against adding the preview-and-edit step. |
| [B05](https://github.com/kommitment-issues/se-project/issues/16) | 3 | 2 | Team — The search query is small, but testing letter case, empty results, and reset rules with hidden items fits 3 points. |
| [B06](https://github.com/kommitment-issues/se-project/issues/17) | 3 | 3 | Tie — Both sized combined category, status, and keyword filtering at 3 points. |
| [B07](https://github.com/kommitment-issues/se-project/issues/18) | 5 | 5 | Tie — Both rated private claim storage, open-listing checks, and keeping clues off public pages at 5 points. |
| [B08](https://github.com/kommitment-issues/se-project/issues/19) | 5 | 5 | Tie — Both counted finder and moderator access checks and showing the decision privately to the claimant. |
| [B09](https://github.com/kommitment-issues/se-project/issues/20) | 3 | 5 | Team — Confirming a return is a simple yes-or-no update handled by one conditional SQLite `UPDATE`, while the AI overestimated simultaneous confirmations on a small campus app. |
| [B10](https://github.com/kommitment-issues/se-project/issues/21) | 5 | 3 | Team — Saving a report is simple, but our team kept extra testing buffer so reporter details and reasons stay private under RA 10173. |
| [B11](https://github.com/kommitment-issues/se-project/issues/22) | 5 | 5 | Tie — The AI pointed out that hiding a listing affects the moderator queue, browse, search, direct links, and photos, so the team updated the estimate from 3 to 5 points. |
| [B12](https://github.com/kommitment-issues/se-project/issues/23) | 5 | 8 | Team — A single optional JPEG/PNG input with browser preview and basic PHP file-type and 2 MB checks is familiar to build without an 8-point workflow. |

## Three largest differences

1. **[B12](https://github.com/kommitment-issues/se-project/issues/23) · Attach an optional item photo (Team 5 vs. AI 8)** — The AI treated optional photo upload and storage as an 8-point high-risk workflow, while for our developers a single optional JPEG or PNG input with preview and basic PHP file checks is straightforward. We kept the estimate at **5 points**.
2. **[B09](https://github.com/kommitment-issues/se-project/issues/20) · Confirm the item was returned (Team 3 vs. AI 5)** — The AI added effort for simultaneous confirmations, while on our campus app confirming handover is a simple authorized update handled by one conditional SQLite query. We kept the estimate at **3 points**.
3. **[B10](https://github.com/kommitment-issues/se-project/issues/21) · Flag an unsafe listing (Team 5 vs. AI 3)** — The AI sized saving a report at 3 points, while our team kept extra testing buffer so reporter names and reasons stay private under RA 10173. We kept the estimate at **5 points**.

## Estimation Considerations

The team considered implementation complexity, testing effort, dependencies, and uncertainty when estimating backlog items. Story points describe relative effort, not a fixed number of hours.

### Story point guidelines

| Points | Expected complexity |
|---|---|
| 1 | Small change with minimal uncertainty |
| 2 | Simple feature using an existing structure |
| 3 | Basic validation or database interaction |
| 5 | Multiple steps and additional testing |
| 8 | Complex workflow with several dependencies |
| 13 | Large feature requiring decomposition |
| 21 | Feature requiring substantial decomposition |

### Factors affecting estimates

- Posting requires form validation and database storage, including checks that invalid submissions save no listing.
- Search requires testing different keywords, case differences, and empty results. Filters must also work with the current keyword and visibility rules.
- Claim verification requires permission checks so only the responsible finder or a moderator can review private clues.
- Handover confirmation requires testing repeated and simultaneous requests so only one handover succeeds.
- Photo uploads require file validation, previews, and storage, including checks for unsupported and oversized files.
- Moderation requires testing different account roles and checking that hidden listings stay inaccessible through browse, search, and direct links.
- Shared setup, database structure, and account access are shared dependencies across Sprint 1 features.

### Reference item rationale

[B03 / Issue #14](https://github.com/kommitment-issues/se-project/issues/14), opening a listing from the results, is our two-point reference because it primarily retrieves and displays an existing record using the shared database structure and visibility rules, while keeping private proof and contact details off the page and blocking direct links to hidden listings.
