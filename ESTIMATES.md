# Estimates

**Suggested reference for team approval** — [B03](https://github.com/kommitment-issues/se-project/issues/14) · Open a listing from the results = 2 points. Assume the listing data and visibility rule already exist. Confirm a reference before voting.

## Planning poker

Vote order is Beomarc, Marco, Maria Fatima, Marc. Reveal together using 1, 2, 3, 5, 8, 13 or 21. Record the first round before discussing differences. Have the highest and lowest voters explain, then vote again. Split any final estimate of 13 or more and estimate the smaller issues.

Keep the actual first votes and what the discussion uncovered for at least five items with differing first votes. A dash means no result has been recorded.

| Item | First votes | Final | What the discussion uncovered |
|---|---|---:|---|
| [B01](https://github.com/kommitment-issues/se-project/issues/12) · Post a found item | — | — | — |
| [B02](https://github.com/kommitment-issues/se-project/issues/13) · Browse recent listings | — | — | — |
| [B03](https://github.com/kommitment-issues/se-project/issues/14) · Open a listing from the results | — | — | — |
| [B04](https://github.com/kommitment-issues/se-project/issues/15) · Report a lost item | — | — | — |
| [B05](https://github.com/kommitment-issues/se-project/issues/16) · Search listing descriptions | — | — | — |
| [B06](https://github.com/kommitment-issues/se-project/issues/17) · Filter by category and status | — | — | — |
| [B07](https://github.com/kommitment-issues/se-project/issues/18) · Send a private ownership clue | — | — | — |
| [B08](https://github.com/kommitment-issues/se-project/issues/19) · Review a pending claim | — | — | — |
| [B09](https://github.com/kommitment-issues/se-project/issues/20) · Confirm the item was returned | — | — | — |
| [B10](https://github.com/kommitment-issues/se-project/issues/21) · Flag an unsafe listing | — | — | — |
| [B11](https://github.com/kommitment-issues/se-project/issues/22) · Hide a reported listing | — | — | — |
| [B12](https://github.com/kommitment-issues/se-project/issues/23) · Attach an optional item photo | — | — | — |

## AI comparison

After planning poker, give a fresh AI session at least eight [backlog items](BACKLOG.md) including the agreed reference. Provide only their titles, descriptions, checks and the two-point reference. Keep all other votes and estimates private until the AI responds.

| Item | Team | AI | Who is closer, and why? |
|---|---:|---:|---|
| [B01](https://github.com/kommitment-issues/se-project/issues/12) | — | — | — |
| [B02](https://github.com/kommitment-issues/se-project/issues/13) | — | — | — |
| [B03](https://github.com/kommitment-issues/se-project/issues/14) | — | — | — |
| [B04](https://github.com/kommitment-issues/se-project/issues/15) | — | — | — |
| [B05](https://github.com/kommitment-issues/se-project/issues/16) | — | — | — |
| [B06](https://github.com/kommitment-issues/se-project/issues/17) | — | — | — |
| [B07](https://github.com/kommitment-issues/se-project/issues/18) | — | — | — |
| [B08](https://github.com/kommitment-issues/se-project/issues/19) | — | — | — |
| [B09](https://github.com/kommitment-issues/se-project/issues/20) | — | — | — |
| [B10](https://github.com/kommitment-issues/se-project/issues/21) | — | — | — |
| [B11](https://github.com/kommitment-issues/se-project/issues/22) | — | — | — |
| [B12](https://github.com/kommitment-issues/se-project/issues/23) | — | — | — |

## Three largest differences

After the comparison, rank the absolute point differences. For each of the top three, explain in one or two sentences which tool, user need or team constraint affected the estimate. Record the team's decision and update the board, [sprint total](SPRINT1.md) and [AI log](AI_LOG.md) if needed.

## Estimation Considerations

The team will consider implementation complexity, testing effort, dependencies and uncertainty when estimating backlog items. Story points describe relative size, not a fixed number of hours. The guidelines below support discussion; the team will agree on estimates during planning poker.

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

Any item estimated at 13 or more must be split into smaller items and estimated again before sprint selection.

### Factors affecting estimates

- Posting requires form validation and database storage, including checks that invalid submissions save no listing.
- Search requires testing different keywords, case differences and empty results. Filters must also work with the current keyword and visibility rules.
- Claim verification requires permission checks so only the responsible finder or a moderator can review private clues.
- Handover confirmation requires testing repeated and simultaneous requests so only one handover succeeds.
- Photo uploads require file validation, previews and storage, including checks for unsupported and oversized files.
- Moderation requires testing different account roles and checking that hidden listings stay inaccessible through browse, search and direct links.
- Shared setup, database structure and account access are dependencies to clarify before voting, especially for the first sprint.

### Reference item rationale

[B03 / Issue #14](https://github.com/kommitment-issues/se-project/issues/14), opening a listing from the results, is the proposed two-point reference because it primarily retrieves and displays an existing record. This assumes the database structure and listing visibility rules already exist.

Its checks also require private proof and contact details to stay off the page, and direct links to hidden listings to reveal no item data. Confirm those assumptions and the reference with the team before comparing the other eleven items against it.
