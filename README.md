# Team Kommitment Issues — Software Engineering Project

Section: 9413-AY226

Document date: 2026-12-11

Project: Campus Lost and Found (Idea 2), selected by majority vote.

Repository: https://github.com/kommitment-issues/se-project

Project Board: https://github.com/orgs/kommitment-issues/projects/1

## Lab 3 planning

Start with the [project charter](CHARTER.md) and [backlog](BACKLOG.md). The [estimate log](ESTIMATES.md), [risk register](RISKS.md) and [Sprint 1 plan](SPRINT1.md) are complete for the Sprint 1 planning session. Beomarc Andrew D. Cartoneros also uses [@Beomarc-Cartoneros](https://github.com/Beomarc-Cartoneros) for Lab 3 contributions.

## Working Agreement

### Sprint 1 roles

- Product Owner: Beomarc Andrew D. Cartoneros
- Scrum Master: Marco Enrico Go
- Developers: Maria Fatima Hanginon, Marc Restan Revilloza

Roles rotate every sprint.

| Question | Our agreement |
|---|---|
| Where do we talk? | We use our Messenger group chat for quick updates and blockers, and GitHub issues for tasks and decisions that affect the work. |
| When do we meet? | We post a short Daily Scrum update in chat by 9 p.m. on weekdays and hold sprint meetings on lab day. |
| How fast do we reply? | We reply within 24 hours on school days. |
| How do we decide? | We discuss the options, then take a majority vote. The Product Owner breaks ties on priorities. |
| What if someone cannot finish a task? | We tell the Scrum Master at least two days before the deadline when possible. If the blocker comes up later, we flag it as soon as we know so the team can adjust the work. |
| What if someone stops contributing? | We check in with the teammate first and agree on what they can take on. If the problem continues, we raise it with the instructor. |

## Definition of Done

- [ ] Meets the acceptance criteria in the issue.
- [ ] Reviewed by at least one other team member.
- [ ] All applicable tests or document checks pass; results are recorded in the issue or pull request.
- [ ] Contains no passwords or tokens; personal information appears in public documents only with the person's permission and when needed for the task.
- [ ] README or related documentation is updated when behavior or agreements change.
- [ ] AI assistance is recorded in AI_LOG.md when used.

Team agreement confirmed on: 2026-12-11

## Team Reflection

### 1. Which Agile value will be hardest for our team, and why?

“Customer collaboration over contract negotiation” will likely be the hardest Agile value for our team to sustain. Student organization officers, classmates, and campus staff have busy schedules, so getting feedback during every two-week sprint may be difficult. If we book short check-ins early, we can test our assumptions with users before we build too much around them.

### 2. Which risk did the AI get wrong or exaggerate, and how did we know?

The AI may have overstated how often two people would try to claim the same item on our campus board. Based on the small audience we expect, we would prioritize false claims and posts that expose student IDs, then revisit that ranking after a pilot. We would still make the status change conditional on the item being unclaimed, so only one claim can succeed.

### 3. What will our Scrum Master do if a task is stuck in In Progress for too long?

Our team treats a task as stuck if it stays in In Progress for more than two school days without a commit, issue comment, or Daily Scrum update. Marco will message the assignee to find out whether the blocker is technical, unclear scope, or a schedule conflict. If it is still blocked 24 hours later, he will raise it in the group chat so we can pair on the fix, split the task, or reassign part of it.

## Planning Reflection

Team answers confirmed on 2026-12-20 after planning poker and the capacity check.

### 1. Which estimate are we least sure about, and why?

Reviewing a pending claim looks hardest to size because we still need to learn who can verify ownership on campus. If staff need to step in when a finder is unsure, we may need another review step and additional permission checks.

### 2. Which risk worries us most, and what will its owner do this sprint?

A finder could accidentally publish a student number in the description of a lost ID. Beomarc will test the posting reminder with a fictional ID and check that the listing page never displays private account details.

### 3. If Sprint 1 falls behind, what will we cut or change first?

We would show the full description in an expandable row instead of building a separate detail page. Students could still post a report and inspect a match, and we would keep the visibility checks in both views.
