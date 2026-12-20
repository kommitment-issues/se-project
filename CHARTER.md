# Project Charter: Campus Lost and Found

## Vision

For students and staff who lose belongings on campus, Campus Lost and Found is a web app that brings scattered chat posts and office notices into one searchable list and lets a finder verify a claim privately before returning an item. Unlike scrolling group chats or visiting each campus office, it keeps every report in one place and confirms ownership before any handover.

## Users

These groups are **to confirm** in the [planned interviews](INTERVIEW.md). We have no interview findings yet.

- Students, faculty and staff looking for a missing item or reporting one they found.
- Campus moderators who review reports and help resolve disputed handovers.

## MVP scope

**In scope (to confirm with users)**

- Post a lost or found item with its category, approximate location, date and description.
- Attach one optional photo after checking it for identifying details.
- Browse listings, search descriptions and filter by category and status.
- Provide a private ownership clue for the finder or a moderator to check.
- Record a completed handover and mark the listing claimed.
- Report a listing and allow a moderator to hide it.

**Out of scope for the first release**

- Automated image matching or face recognition.
- Live GPS tracking and maps of exact pickup locations.
- Direct messaging, payments and finder rewards.
- Integration with university identity systems or a separate mobile app.

## Success criteria

1. At least four of five student testers can post a fictional found item without help in under two minutes.
2. At least four of five testers can find the correct entry among 20 sample listings in under one minute using search or filters.
3. In a test with a finder, claimant and unrelated user, the unrelated user cannot see the ownership clue or close the claim. Only one handover succeeds when the finder confirms twice.

## Constraints

- **Schedule** — Sprint 1 runs January 5–18, 2027. February 1, 2027 is the end of Sprint 2 and our project deadline target for the demo.
- **Team** — Four members. Reserve two 90-minute sessions per person per week (about three hours) as the capacity assumption, confirmed at Sprint 1 planning on 2026-12-20.
- **Tools** — Plain PHP renders HTML pages and handles forms. SQLite stores listings and claims through PHP's PDO extension. Use plain CSS for layout and optional JavaScript for photo previews. Start with a local PHP demo and keep the database outside the public web folder.
- **Data** — Use fictional listings and test accounts until the team agrees on moderation, access, retention and handover procedures.
