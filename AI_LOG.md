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
- What we changed: Simplified the original framework proposal to plain PHP, SQLite, HTML and CSS with optional JavaScript so we can start with familiar tools. Marked user needs as assumptions, separated optional photos from text posting, confirmed the Sprint 1 scope, estimates and owners, and raised B11 to 5 points after the AI estimate comparison.
- Reviewed by: Beomarc Andrew D. Cartoneros, Marco Enrico Go, Maria Fatima Hanginon, and Marc Restan Revilloza (2026-12-20).

The independent AI estimate comparison (Claude) is recorded in [ESTIMATES.md](ESTIMATES.md), including the three largest differences and the team's decisions: B12 kept at 5 points, B09 kept at 3 points, B10 kept at 5 points, and B11 raised from 3 to 5 points.
