# Team AI Usage Log

Team: Kommitment Issues

Section: 9413-AY226

Document date: 2026-12-11

Members: Beomarc Andrew D. Cartoneros, Marco Enrico Go, Maria Fatima Hanginon, Marc Restan Revilloza

Team roles and GitHub usernames: [TEAM.md](TEAM.md)

Repository: https://github.com/kommitment-issues/se-project

## 2026-12-11 - Lab 2 team entry

- Team: Kommitment Issues
- Tool: ChatGPT
- What we asked: For both project ideas (Org Event and Attendance Manager and Campus Lost and Found), list the 8 biggest technical, people, schedule, and legal or privacy risks for a four-person student team building the project in one semester, and check privacy considerations against RA 10173.
- What it gave us: [Eight project risks per idea with suggested mitigations](PROCESS.md#risk-review) covering technical, operational, schedule, and RA 10173 data privacy risks.
- What was wrong or missing: The AI overstated the likelihood of overlapping simultaneous claims at our expected campus traffic scale for Campus Lost and Found. It also missed two practical risks: proxy check-ins on a non-QR member list (Idea 1) and unclear physical custody or handover of found items (Idea 2).
- How we checked it: We compared the privacy points against the National Privacy Commission copy of RA 10173 and reviewed all 16 generated risks against our campus workflows, four-person team size, and one-semester schedule, recording our Agree, Disagree, or Unsure verdicts and reasons in PROCESS.md.
- What we changed: We marked our team verdicts on all 16 risks, added the two missed risks, selected our top three risks and mitigations for each idea in PROCESS.md, and noted that claim status updates should be conditional on the item still being unclaimed.
- Reviewed by: Beomarc Andrew D. Cartoneros (2026-12-11); Maria Fatima Hanginon, Marc Restan Revilloza, and Marco Enrico Go (2026-12-13).

## 2026-12-17 - Lab 3 planning entry

- Team: Kommitment Issues
- Tool: ChatGPT (Codex)
- What we asked: Turn the chosen Campus Lost and Found idea into a project charter, a prioritized backlog, a risk register and materials for planning poker and Sprint 1. Recommend a practical stack for a four-person team.
- What it gave us: A suggested web stack, four epics, twelve backlog items, ten scored risks, a voting sheet and a suggested first sprint covering posting, browsing and viewing reports. Codex created the four epic issues and twelve linked stories on GitHub.
- What was wrong or missing: No interview results, personal availability or team votes were available. The last recorded sprint end date does not establish the final course deadline.
- How we checked it: Codex compared the plan with the Week 3 handout, TEAM.md, the selected idea, the interview plan and the sprint dates and risks in PROCESS.md. The team reviewed the proposed scope and estimates during planning poker.
- What we changed: Simplified the original framework proposal to plain PHP, SQLite, HTML and CSS with optional JavaScript so we can start with familiar tools. Marked user needs as assumptions, separated optional photos from text posting, and confirmed the Sprint 1 scope, estimates and owners.
- Reviewed by: Beomarc Andrew D. Cartoneros, Marco Enrico Go, Maria Fatima Hanginon, and Marc Restan Revilloza (2026-12-20).

## 2026-12-20 - Lab 3 AI estimate comparison

- Team: Kommitment Issues
- Tool: Claude
- What we asked: Estimate all twelve Campus Lost and Found backlog items in story points (`1, 2, 3, 5, 8, 13, 21`) using only their titles, user stories, acceptance checks, and `#14 / B03 = 2 points` as the reference, without seeing our team's votes.
- What it gave us: Story-point estimates and one-sentence reasons for all twelve backlog items (46 points total), flagging `B09`, `B11`, and `B12` as the highest-risk items.
- What was wrong or missing: The AI rated `B12` (optional photo upload) at 8 points and `B09` (handover confirmation) at 5 points, overweighting file-upload complexity and simultaneous handover collisions for our small campus app, while giving `B02`, `B05`, and `B10` slightly lower scores than our team's setup and RA 10173 privacy testing buffer.
- How we checked it: We compared all twelve AI estimates side-by-side against our Round 1 team votes in [ESTIMATES.md](ESTIMATES.md) and reviewed the three largest point gaps against our PHP/SQLite stack and campus scope.
- What we changed: We raised `B11` from 3 to 5 points (matching our 3.75 raw vote average and cross-page hiding scope), kept `B12` at 5, `B09` at 3, and `B10` at 5, and updated all twelve `Estimate` values on the Project Board.
- Reviewed by: Beomarc Andrew D. Cartoneros, Marco Enrico Go, Maria Fatima Hanginon, and Marc Restan Revilloza (2026-12-20).
