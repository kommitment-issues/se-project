# Campus Lost and Found backlog

The four epics group twelve stories. The stories below are in Product Owner priority order. Each title links to its GitHub issue.

## Epics

### [E1 · Publish lost and found reports](https://github.com/kommitment-issues/se-project/issues/8)

Students and staff can describe an item without exposing private ownership clues. Cover found reports, lost reports and optional photos.

### [E2 · Find a matching listing](https://github.com/kommitment-issues/se-project/issues/9)

Campus users can browse, inspect and narrow visible listings to locate a possible match.

### [E3 · Verify claims and record handovers](https://github.com/kommitment-issues/se-project/issues/10)

Claimants can give proof privately. A finder or moderator can review it and close a single handover.

### [E4 · Moderate unsafe listings](https://github.com/kommitment-issues/se-project/issues/11)

Campus users can flag unsafe content and moderators can remove it from view.

## Backlog items

### [B01 · Post a found item](https://github.com/kommitment-issues/se-project/issues/12)

Epic: [#8](https://github.com/kommitment-issues/se-project/issues/8)

A finder can post an item so that its owner can locate it without seeing private proof.

Done when:

- A signed-in finder sees a reminder to omit IDs and contact details, then submits a category, general location, date and description without a photo. One Found listing appears.
- Omitting a required field shows a field-specific error and saves no listing.

### [B02 · Browse recent listings](https://github.com/kommitment-issues/se-project/issues/13)

Epic: [#9](https://github.com/kommitment-issues/se-project/issues/9)

A campus user can browse the newest listings so that they can spot a recently reported item.

Done when:

- Visible listings appear newest first with category, general location, date and status. Hidden listings are excluded.
- With no visible listings, the page explains that no reports are available.

### [B03 · Open a listing from the results](https://github.com/kommitment-issues/se-project/issues/14)

Epic: [#9](https://github.com/kommitment-issues/se-project/issues/9)

A campus user can open a listing so that they can check whether its description matches their item.

Done when:

- Choosing a visible result shows its description, category, general location, date and status.
- The page omits private proof and account contact details. A direct link to a hidden listing shows no item data.

### [B04 · Report a lost item](https://github.com/kommitment-issues/se-project/issues/15)

Epic: [#8](https://github.com/kommitment-issues/se-project/issues/8)

An owner can describe a missing item so that someone who finds it knows it has been reported.

Done when:

- Submitting the required category, location, date and description with Lost selected creates one Lost listing.
- The preview shows the public text and lets the owner correct it before publication.

### [B05 · Search listing descriptions](https://github.com/kommitment-issues/se-project/issues/16)

Epic: [#9](https://github.com/kommitment-issues/se-project/issues/9)

A student can search for a keyword so that they can find possible matches quickly.

Done when:

- Searching for UMBRELLA finds a visible description containing umbrella, regardless of case.
- An unmatched term shows a clear empty result. Clearing it restores all otherwise eligible listings.

### [B06 · Filter by category and status](https://github.com/kommitment-issues/se-project/issues/17)

Epic: [#9](https://github.com/kommitment-issues/se-project/issues/9)

A student can narrow results so that they can focus on relevant reports.

Done when:

- A category and one of Lost, Found or Claimed can be applied together. Every result matches both and any current keyword.
- Clearing the filters keeps the keyword and never reveals hidden reports.

### [B07 · Send a private ownership clue](https://github.com/kommitment-issues/se-project/issues/18)

Epic: [#10](https://github.com/kommitment-issues/se-project/issues/10)

A claimant can privately describe a distinguishing feature so that a finder can check ownership.

Done when:

- A signed-in claimant can send a nonempty clue for an available Found listing and sees a pending confirmation.
- The clue stays off public pages. Empty clues and claims on closed listings are rejected.

### [B08 · Review a pending claim](https://github.com/kommitment-issues/se-project/issues/19)

Epic: [#10](https://github.com/kommitment-issues/se-project/issues/10)

A finder or moderator can check private proof so that they can decide whether to arrange pickup.

Done when:

- Only the finder responsible for the report or a moderator can review and accept or reject the clue. An unrelated account is denied.
- The claimant can see the decision. Acceptance leaves the listing unclaimed until handover.

### [B09 · Confirm the item was returned](https://github.com/kommitment-issues/se-project/issues/20)

Epic: [#10](https://github.com/kommitment-issues/se-project/issues/10)

A finder or moderator can confirm a handover so that the item stops accepting claims.

Done when:

- After an accepted claim and physical pickup, an authorized confirmation changes Found to Claimed and records the handover time.
- A second simultaneous confirmation cannot replace the first. New claims are refused.

### [B10 · Flag an unsafe listing](https://github.com/kommitment-issues/se-project/issues/21)

Epic: [#11](https://github.com/kommitment-issues/se-project/issues/11)

A campus user can report a listing so that a moderator can check exposed personal information.

Done when:

- Selecting a reason on a visible listing creates a report linked to the item and shows a receipt.
- A missing reason is rejected. The reporter and reason remain off the public listing.

### [B11 · Hide a reported listing](https://github.com/kommitment-issues/se-project/issues/22)

Epic: [#11](https://github.com/kommitment-issues/se-project/issues/11)

A moderator can hide a reported listing so that others cannot keep viewing sensitive content.

Done when:

- A moderator can open a report and hide the listing. Browse, search and direct links no longer expose the item or photo.
- An ordinary user cannot access the report queue or hide someone else's listing.

### [B12 · Attach an optional item photo](https://github.com/kommitment-issues/se-project/issues/23)

Epic: [#8](https://github.com/kommitment-issues/se-project/issues/8)

A poster can preview one photo so that a reader can recognize an item without exposing private details.

Done when:

- One JPEG or PNG up to 2 MB can be previewed and removed before posting. A reminder warns against showing faces, IDs or serial numbers.
- An unsupported or oversized file shows a clear error. The poster can still submit without a photo.
