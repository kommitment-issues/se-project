# Our Process

Team: Kommitment Issues

Section: 9413-AY226

Document date: 2026-12-11

Members: Beomarc Andrew D. Cartoneros, Marco Enrico Go, Maria Fatima Hanginon, Marc Restan Revilloza

Team roles and GitHub usernames: [TEAM.md](TEAM.md)

Repository: https://github.com/kommitment-issues/se-project

## Choosing a process

- [Idea 1 — Org Event and Attendance Manager](https://github.com/kommitment-issues/se-project/issues/1)
- [Idea 2 — Campus Lost and Found](https://github.com/kommitment-issues/se-project/issues/2)

| Question | Idea 1 — Org Event and Attendance Manager | Idea 2 — Campus Lost and Found |
|---|---|---|
| Are requirements fixed and well understood? | Partly. Officers know they need event setup and attendance records. We still need to confirm how they handle corrections and which check-in method works at real events. | Partly. Posting and searching are clear. We still need to confirm who verifies claims and what proof they need. |
| Could a failure harm people or break the law? | Yes. Incorrect records could affect clearances, and exposing names or attendance history could create privacy problems. | Yes. A false claim could give an item to the wrong person, and photos or descriptions could expose personal data. |
| Will requirements change as users try it? | Likely. A trial event could change what officers need from check-in, corrections, or attendance summaries. | Likely. Trial posts and claims could reveal missing filters, unclear statuses, or gaps in moderation. |
| Can users give us feedback often? | Potentially. We can show prototypes to organization officers and members during the sprints, subject to their availability. | Potentially. Students and campus staff can try sample posts and claims, subject to their availability. |
| Will it run as a live online service? | Planned. Officers and members would use a shared web app to see current events and check in. | Planned. Campus users would need up-to-date listings and claim statuses. |

## Our decision

We will use Scrum with DevOps habits, with 2-week sprints.

Why it fits our project:

We can test a small workflow each sprint, such as event check-in with organization officers or claim confirmation with campus users, and use their feedback to plan the next sprint. For either idea, we’ll review changes through pull requests and run repeatable checks before deployment. Before using real data, we’ll review what we collect, who can see it, and when we delete it under RA 10173, then test those controls with sample data.

## Sprint dates

These baseline dates are provisional until checked against the class schedule.

| Sprint | Start date | End date |
|---|---|---|
| Sprint 0 — Preparation | 2026-12-11 | 2026-12-17 |
| Sprint 1 | 2027-01-04 | 2027-01-14 |
| Sprint 2 | 2027-01-18 | 2027-01-28 |

## Risk review

### Idea 1 — Org Event and Attendance Manager

| Risk (from AI) | Verdict (Agree / Disagree / Unsure) | Reason |
|---|---|---|
| Weak venue connection slows check-in | Agree | Check-in depends on a working connection when many members arrive at once. A trial at the venue can show how disruptive a connection loss would be. |
| Session code is shared outside the venue | Agree | Members can forward a code in chat, so entering the code alone does not establish that someone is present. |
| Duplicate names or repeated check-ins affect clearances | Agree | Records attached to the wrong member or counted twice could change the attendance totals officers use. |
| Permissions or exports expose attendance histories | Agree | Full logs contain identifiable attendance records. Access and exports should be limited to authorized officers. |
| Parallel paper records conflict with the app | Agree | If officers fall back to paper during a busy event, they need a way to reconcile the two lists. |
| Nobody owns attendance corrections | Unsure | A secretary may already handle corrections. Ask officers who makes corrections now and how they resolve them before clearance deadlines. |
| Imports, corrections, and exports expand scope | Agree | Bulk imports and detailed exports can take time away from getting event setup and check-in working within the semester. |
| A pilot starts before privacy rules are agreed | Disagree | We will test with fictional rosters and hold off on a live pilot until the organization confirms the notice and retention rules. |

**Risk the AI missed.** A person could check in an absent friend through the searchable member list. Limit list-based check-in to authorized officers and have them verify who is present.

| Priority | Top risk | How we will reduce it |
|---|---|---|
| 1 | Attendance histories are exposed. | Limit full attendance logs and exports to authorized officers. Test with a member account that must be denied access. |
| 2 | Duplicate names or check-ins make reports inaccurate. | Use one attendance record per member per event. Test two members with the same name and a repeat check-in by the same member. |
| 3 | Weak connectivity slows check-in. | Run a trial at the venue and agree on how officers will record and reconcile attendance if the connection drops. |

**RA 10173 privacy check.** The app would link member names or roster identifiers to event attendance and possibly check-in times. Before a real pilot, confirm the lawful basis with the organization, explain what data is used for attendance and clearances, limit roster and report access to authorized users, and agree on when to delete identifiable records and exports. Use fictional rosters during development and keep real attendance data out of the public repository.

### Idea 2 — Campus Lost and Found

| Risk (from AI) | Verdict (Agree / Disagree / Unsure) | Reason |
|---|---|---|
| Photos or descriptions expose personal data | Agree | A post can reveal identifying information if a finder uploads a photo of a school ID or includes contact details. |
| Public identifying details enable false claims | Agree | Someone could repeat a serial number or distinguishing mark from the listing when asked to prove ownership. |
| Overlapping claims create conflicting records | Disagree | We expect this to be lower priority than false claims or ID exposure at the planned scale. Make the claim update conditional on the item still being unclaimed and verify the assumption during a pilot. |
| Duplicate or stale listings make search unreliable | Agree | Old and repeated listings can send users to the wrong office or make an already returned item look available. |
| Unavailable moderators leave disputes unresolved | Agree | Classes and exams can create gaps in coverage, so the team should agree on a backup. |
| Users keep posting in separate channels | Agree | People may keep using familiar group chats if creating a listing on the board takes longer. |
| Photos and moderation take time away from core features | Agree | Uploads add storage, validation, and review work. Keeping photos optional helps the team prioritize posting, search, and claims. |
| Claimant details and photos are kept too long | Agree | Closed listings and claim records can still contain personal data. Set a retention period based on why each record is needed. |

**Risk the AI missed.** The app can show that an item is available without making clear who physically has it. The team should agree on who holds found items and who is responsible for handing them over.

| Priority | Top risk | How we will reduce it |
|---|---|---|
| 1 | Public listings expose personal data. | Give users clear photo and description rules and allow moderators to hide posts that expose IDs, faces, or contact details. |
| 2 | An item goes to the wrong claimant. | Keep one distinguishing detail private so an authorized poster or moderator can use it to confirm the claim. |
| 3 | Disputes and reports go unresolved. | Agree on a moderation rota and name a backup for disputed claims before a campus pilot. |

**RA 10173 privacy check.** The app would handle personal information if poster or claimant records are identifiable, or if users include identifiable information in photos or descriptions. Before a real pilot, confirm the lawful basis for storing that information, explain which fields are public and which are private, collect only what is needed for listings and claims, and set a removal schedule for closed listings and private claim records. Test with fictional posts that include examples of what moderators should hide.

Privacy reference — [National Privacy Commission, Data Privacy Act of 2012](https://privacy.gov.ph/data-privacy-act/)
