# AI-USE.md — Log of AI usage

**Case:** MakerLoan · **Milestones:** 1 (branch `Itr1`, sections 1–6) and 2 (branch `Itr2`, section 7) · **Course:** INCS508, Winter 2026

Every AI interaction is documented below with: date, tool and team member; purpose and output produced; and how the output was verified, tested and modified.
Please correct any entry that does not match what really happened.

## 1. Tools used
| Tool | Model | Used for |
|---|---|---|
| Claude (Anthropic), chat interface with file, shell and browser tools | Claude Sonnet 5.5 |   writing the README files, running tests of the prototype in a headless browser |

No other AI tool was used for this milestone.

## 2. Inputs given to the AI
- Screenshots of the Milestone 1 description (deliverables, SRS guidelines, prototype guidelines, repository and submission rules, AI-USE rules, grading checklist).
- The MakerLoan case description (`Case – MakerLoan.pdf`).
- Course material: the Week 7 IEEE SRS template (`.doc`, plus the example SRS documents) and the Week 8 PDRE lecture slides.
- Instruction from the team: produce the SRS and the prototype exactly as the milestone requires.

## 3. Log of AI interactions
| # | Date | Tool | Team member | Purpose | Output produced | How the output was verified, tested and modified |
|---|---|---|---|---|---|---|
| 1 | 2026-11-26 | Claude Sonnet 5.5 | Team (shared session) | Understand the milestone and find out what was missing | Questions: which case, and the Week 7/8 template and PDRE material | Team supplied the case PDF and the Week 7/8 files. Nothing to verify. |

| 2 | 2026-11-26 | Claude Sonnet 5.5 | Team (shared session) | Write `README.md`, `M1/prototype/README.md` (demo script) and this file | The three documents | The timing claims of the demo script (steps 12–14: release after +1 day, reminder after +6 hours, overdue notices, presumed-lost after two +7-day jumps) were run and confirmed. |
| 3 | 2026-11-27 | Claude Sonnet 5.5 | Team (shared session) | Publish the files to GitHub | Repository (created private, made public on 2026-11-27), `main` and `Itr1` branches, one commit per file | After each commit the content on GitHub was compared with the local file by SHA-256 hash. The commits are all under the account Saeedxz1. |
| 5 | 2026-11-28 | Claude Opus 5.5 | Team (Saeed Mahmoud's session) | Review F1 (R01–R03), which had no reviewer after a team member left | The F1 row of the README "Team review" table | R01–R03 checked against the case PDF; demo steps 2, 3 and 16 run in an automated browser (all prototype checks pass); the team reads the findings and decides whether to change R03 |
| 6 | 2026-11-28 | Claude Sonnet 5.5 | Jana Harfouche | Help review F5 and record the review | My row in the README Team review table | I ran demo steps 13, 14 and 15 myself and agreed every finding |
| 7 | 2026-11-30 | Claude Opus 5.5 | Ahmed Walid | Help review F4 and record the review | My row in the README Team review table | Claude ran demo steps 1, 5, 9 and 10 in my browser at my request; I read and agreed every finding before it was committed |
| 8 | 2026-11-30 | Claude Opus 5.5 | Saeed Mahmoud | Review F3 (R07–R09) and record the review | The F3 row of the README "Team review" table | R07–R09 checked against the case PDF; demo steps 7, 8 and 11 run in an automated browser (all prototype checks pass); Saeed reads the findings |
| 9 | 2026-11-30 | Claude Opus 5.5 | Ahmed Mohamed | Help review F2 and record the review | My row in the README Team review table | Claude ran demo steps 4, 6 and 12 at my request; I read and agreed every finding |
| 10 | 2026-11-30 | Claude Opus 5.5 | Saeed Mahmoud | Resolve the findings of the README "Team review" table | Edits to `M1/SRS.md` (R03–R08, R10, R11, R13–R15, BR-04, Section 7.1, Appendix C T8, Appendix D.2) and to the demo script in `M1/prototype/README.md` (steps 5 and 7, prototype limits) | All 70 prototype checks pass; demo steps 4–7 and 9–10 were run in order without a reset and behave as described; each changed requirement keeps one type, one feature and a fit criterion |

## 4. What the AI generated and what people must own

- **GitHub publication:** Claude created the private repository `Saeedxz1/incs508-ws26-makerloan`, the `Itr1` branch and the first commits through the browser, signed in as Saeedxz1 (Saeed Mahmoud), at the team's request. Commits by the other members are made by those members with their own GitHub accounts.
- **Seed data:** names, IDs, items and loan history in the prototype are invented for the demonstration. The loan history comes from a seeded pseudo-random generator.

## 5. Verification by the team
The checks that were run are listed in the last column of Section 3. Team review: the team read the SRS against the case description, ran the prototype's demo script in a browser, and compared the traceability tables in SRS Section 7 with the requirement tags shown in the prototype.

## 6. Declaration
Each team member has read the SRS and the prototype and can explain both.

## 7. Milestone 2 (branch `Itr2`)

### 7.1 Tools and inputs
- Tool: Claude (Anthropic), chat interface with file, shell and browser tools; model Claude Opus 5.5. No other AI tool was used.
- Inputs: screenshots of the Milestone 2 description (deliverables, tag format, grading rules, SRS and prototype guidelines, repository structure, checklist); the `Itr1` branch; the case PDF.
- Team decisions given to the AI: delete feature F2 Reservations (chosen by Saeed Mahmoud from the options the AI listed); choose F6 from a client need in the case.

### 7.2 Log of AI interactions
| # | Date | Tool | Team member | Purpose | Output produced | How the output was verified, tested and modified |
|---|---|---|---|---|---|---|
| 1 | 2026-12-07 | Claude Opus 5.5 | Saeed Mahmoud | Plan Milestone 2: which feature to delete and what F6 should cover | Options with their effect on the business goals; recommendation to delete F2 and to add F6 Inventory and Finance Register (case: K2, DLO7, SH5, scope note SC1) | Saeed chose to delete F2. The F6 topic was checked against the case text: the relation to the finance register is left open (DLO7) and the finance department's records are expected to play a role. |
| 2 | 2026-12-07 | Claude Opus 5.5 | Saeed Mahmoud | Create branch `Itr2` from `Itr1` | Branch `Itr2` | Checked with `git ls-remote`: at creation both branches pointed to the same commit; `Itr1` is not changed by any later step. |
| 3 | 2026-12-07 | Claude Opus 5.5 | Saeed Mahmoud | Adjust the SRS: delete F2, add F6, fix all inconsistencies, tag every change | `M2/SRS.md` (moved from `M1/SRS.md`): `[deleted]` R04–R06 with their Iteration 1 text; `[new]` R16–R21; `[modified]` R01, R07, R11, R13, R14, R15; BR-02 and BR-03 retired, BR-08 added; sections 1–3, 5, 7 and the appendices updated | A script checked: 21 requirement headings in the exact tag format; each tag agrees with a text comparison against `Itr1` (the six untagged requirements are word-for-word unchanged); no ID reused; Section 7.1 agrees with Section 4; 18 active requirements (15 FR, 2 NFR, 1 C); no reference to reservations is left in an active requirement. |
| 4 | 2026-12-07 | Claude Opus 5.5 | Saeed Mahmoud | Update the prototype to the adjusted SRS | `M2/prototype/`: reservations removed (dialog, course reservation, release, Reserved status); new Inventory view for F6; check-out, briefing check, notices, overdue list and report changed as R07, R11, R13, R14 and R15 now say | 81 headless-browser checks, all passing, including checks that no reservation function or view is left and that no R04–R06 tag remains. The demo script was run from top to bottom without a reset; it found one wording problem in step 15 (other overdue notices for Mona), which was fixed. |

| 5 | 2026-12-10 | Claude Opus 5.5 | Ahmed Walid | Review F6: retire, change log, finance export (R19–R21) | Review of R19–R21 and BR-08 against the SRS (glossary, section 7) and the prototype; demo steps 12, 13 and 14 run in a headless browser after steps 4–11; my row in 7.3, committed through my browser signed in as AhmedWalid778 | 20 checks passed (BR-08 reasons only, on-loan refusal, write-off, 5 log entries without edit controls, 29-row CSV with the R21 columns). The checks were run by the AI, not by me in person; I asked Claude to commit. |
| 19 | 2026-12-11 | Claude Opus 5.5 | Ahmed Mohamed | Review F6: add, unique identifiers, edit (R16–R18) | Review of R16–R18 and BR-08 against the SRS (glossary, sections 5.3 and 7; F6 is new, so nothing to compare in `Itr1`); demo steps 9, 10 and 11 plus extra checks (missing fields, wrong formats, roles, retired items) run in a headless browser; my row in 7.3, committed through my browser signed in as Askary1 | 35 checks passed; one extra check found that a drill added with category "power tools" could be checked out to a borrower without a briefing. The checks were run by the AI, not by me in person; I asked Claude to commit. |
| 22 | 2026-12-11 | Claude Opus 5.5 | Saeed Mahmoud | Review the modified R13, R14, R15 (part taken over from Jana Harfouche, who left the team), at Saeed's request | Ran demo steps 4–16 in order and step 17 in a headless browser on the `Itr2` prototype; compared R13–R15 with `Itr1`; review row in 7.3, committed through the browser signed in as Saeedxz1 | All checks passed: reminder, overdue notice and repeat notices; no notices for the written-off loan; Lena flagged presumed lost after 14 days and the manager notified; report shows the 3 retired items with reason and finance number; CSV downloads. The checks were run by the AI, not by Saeed in person. |

### 7.3 Team review of Milestone 2
Each member reviews one part of the changes against the case description and the prototype, then fills in their own row and commits it from their own GitHub account.

| Member | Part reviewed | SRS | Demo steps (`M2/prototype/README.md`) | Reviewed on | Findings |
|---|---|---|---|---|---|
| Ahmed Mohamed | F6: add, unique identifiers, edit (R16–R18) | 4.6, BR-08 | 9, 10, 11 | 2026-12-11 | Steps 9–11 behave as R16–R18 and BR-08 say. Two issues: the category is free text, so an item added as "power tools" (lower case) was checked out without a briefing (R11, BR-04); the glossary has no "Asset tag" entry. Checks run by Claude at my request (7.2, row 19). |
| Saeed Mahmoud | Deleted F2 and the modified R01, R07, R11 | 4.1–4.4 | 2, 4, 6 | 2026-12-10 | No issues found. Steps 2, 4 and 6 behave as R01, R07 and R11 say; R04–R06 are tagged `[deleted]` with their Iteration 1 text unchanged; reservations remain only where the SRS records their deletion. Checks run by Claude at Saeed's request (7.2, row 20). |
| Ahmed Walid | F6: retire, change log, finance export (R19–R21) | 4.6, BR-08 | 12, 13, 14 | 2026-12-10 | Steps 12–14 behave as R19–R21 and BR-08 say; minor wording only: the export's status "Retired" is not in the glossary's status list, and R20's "in that order" is shown newest first. Checks run by Claude at my request (7.2, row 21). |
| Saeed Mahmoud (part taken over from Jana Harfouche, who left the team) | Modified R13, R14, R15 | 4.5 | 15, 16, 17 | 2026-12-11 | No issues found. Steps 15–17 behave as R13, R14 and R15 say: notices stop for the written-off loan, written-off loans leave the overdue list, and the report lists the three retired items with finance number, date and reason. Each `[modified]` tag matches a real change from `Itr1`. Checks run by Claude at Saeed's request (7.2, row 22). |
