# Sprint 1 Plan

**Dates** — January 5–18, 2027, per [PROCESS.md](PROCESS.md).

**Sprint Goal** — A student who finds an item can post a text report, and another student can find it in recent listings and open its details without seeing private contact information.

## Capacity notes

Confirmed capacity uses the charter's planning assumption of three hours per member per week: four members × 3 hours × 2 weeks ≈ **24 hours** for Sprint 1. Because all four members have prelim exams during January 5–18, 2027, we plan for roughly half that allowance (~12–16 hours) and start small with **8 points** across three core stories.

Possible meeting windows are Mondays, Fridays and Sundays, plus Wednesday and Thursday afternoons. These are class-free windows only.

| Member | Role in Sprint 1 | Capacity / time constraint | Planned focus |
|---|---|---|---|
| Beomarc Andrew D. Cartoneros | Product Owner | ~3 hrs/week; reduced by prelim exams (Jan 5–18) | Reviewing the posting flow and testing the demo |
| Marco Enrico Go | Scrum Master | ~3 hrs/week; reduced by prelim exams (Jan 5–18) | Coordinating the sprint and testing setup on a second machine |
| Maria Fatima Hanginon | Developer | ~3 hrs/week; reduced by prelim exams (Jan 5–18) | The form, validation and test data |
| Marc Restan Revilloza | Developer | ~3 hrs/week; reduced by prelim exams (Jan 5–18) | The listing query and visibility checks |

## Items

The team starts with one path from posting to viewing. These [backlog items](BACKLOG.md) are committed for Sprint 1 and are set to To Do on the [Project Board](https://github.com/orgs/kommitment-issues/projects/1).

| Item | Points | Owner |
|---|---:|---|
| [B01](https://github.com/kommitment-issues/se-project/issues/12) · Post a found item | 3 | Maria Fatima Hanginon |
| [B02](https://github.com/kommitment-issues/se-project/issues/13) · Browse recent listings | 3 | Marc Restan Revilloza |
| [B03](https://github.com/kommitment-issues/se-project/issues/14) · Open a listing from the results | 2 | Beomarc Andrew D. Cartoneros |

**Total points** — 8 points (3 + 3 + 2). Marco can coordinate an end-to-end test with two fictional accounts. If capacity drops during the sprint, simplify B03 into an expandable row as noted in the contingency plan.

## Risks to watch this sprint

- [Risk 1](RISKS.md) — The first form sets the standard for what becomes public. Why now: B01 is the first story in the sprint and the privacy reminder ships in it. Beomarc will check the warning and compare public fields with the stored record using fictional data.
- [Risk 3](RISKS.md) — This is the first sprint, so the team has no measured velocity. Why now: prelim exams reduce availability during January 5–18 and the team has no velocity data yet. Marco will compare progress against confirmed availability at the midpoint and flag any stalled or blocked item.

## Sprint Monitoring and Coordination
### Sprint schedule
Sprint start: January 5, 2027
Mid-sprint progress check: January 12, 2027
Sprint review and retrospective: January 18, 2027

### Progress monitoring
The Scrum Master will monitor the GitHub Project Board and coordinate progress updates throughout Sprint 1.

Check for blocked tasks during weekday updates.
Follow up on tasks without progress for two school days.
Coordinate assistance when members encounter blockers.
Review remaining work at the midpoint of the sprint.
Recommend scope adjustments when necessary.

### Contingency plan
If Sprint 1 falls behind, prioritize creating and browsing text-based reports (`B01` and `B02`) and simplify `B03` by showing the full description in an expandable row instead of a separate detail page, while keeping all visibility checks intact.
