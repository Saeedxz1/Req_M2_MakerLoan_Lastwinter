# MakerLoan — Prototype (Milestone 2)

A vibe-coded, clickable prototype of MakerLoan that demonstrates the active features (F1, F3, F4, F5, F6) and requirements (R01–R03, R07–R21) of `../SRS.md`.
It needs **no build, no server and no internet**: plain HTML, CSS and JavaScript. Data is stored in the browser (`localStorage`); sign-in and e-mail are simulated.

**Changes in Iteration 2:** F2 Reservations (R04–R06) is removed — there is no Reserve button, reservation dialog, course reservation or reservation release any more. The new **Inventory** view for the manager implements F6 (R16–R21). The modified requirements R01, R07, R11, R13, R14 and R15 behave as now written in the SRS.

## How to run
**Option A (recommended, works with two tabs everywhere):**
```bash
cd M2/prototype
python3 -m http.server 8000
# open http://localhost:8000 in Chrome, Edge or Firefox
```
**Option B:** double-click `index.html` (works in Chrome and Edge).

Use **Reset demo data** (bottom bar) to return to the starting state at any time. Iteration 2 stores its data under a new key, so old Milestone 1 data in the browser is not reused.

## How it is organised
- **Sign-in screen** — pick a simulated university account (R12). Each browser tab has its own signed-in user, so two tabs can be two people.
- **Bottom bar (demo controls)** — a *simulated clock* (+1 hour, +6 hours, +1 day, +7 days) so time-based requirements (R13, R14) can be shown in seconds, and **Show requirement tags**, which marks every UI element with the requirement it demonstrates (red labels).

| Account | ID | Role | Notes |
|---|---|---|---|
| Mona Hassan | s1001 | Student | Has a valid Power-tools briefing; holds an item due in 30 h |
| Karim Adel | s1002 | Student | No valid briefings (VR briefing expired) |
| Lena Weber | s1003 | Student | Has a loan overdue by 5 days |
| Dr. Anna Klein | t2001 | Staff | Loan overdue by 17 days (presumed lost) |
| Prof. Lea Hoffmann | l3001 | Lecturer | Briefings for power tools and VR |
| Tarek Mansour | a4001 | Loan desk assistant | Designated by the safety officer to record briefings |
| Nora Fischer | a4002 | Loan desk assistant | Not designated |
| Ms. Grace Okafor | o5001 | Safety officer | |
| Mr. Jonas Richter | m6001 | Manager | Maintains the inventory (F6) |

The demo inventory has 28 items, ML-0001 to ML-0028. ML-0028 (label printer) was retired 12 days ago as "broken beyond repair", so the catalog shows 27 items.

Business rules used by the prototype (SRS Section 5.5): student loan 7 days, staff and lecturers 14 days, in-makerspace-only items due 17:00 the same day (BR-01); Power tools and VR headsets need a briefing valid 12 months (BR-04); reminder 24 h before due and overdue notice every 3 days (BR-05); presumed lost after 14 days overdue (BR-06); return conditions good / damaged / incomplete (BR-07); asset tag `ML-` + four digits, finance asset number `FIN-` + year + `-` + four digits, retirement reasons lost / broken beyond repair / disposed, an item on loan can only be retired as lost once its loan is presumed lost (BR-08). All values are in the `RULES` object at the top of `app.js`. BR-02 and BR-03 were deleted with F2.

## Demo script — requirement by requirement
Turn on **Show requirement tags** first; each step names the tag you will see. Follow the steps in order after **Reset demo data**.

| # | Req | Steps |
|---|---|---|
| 1 | **R12** | Open the app: the sign-in screen offers only university accounts and asks for no password. |
| 2 | **R01** | Sign in as **Mona**. The *Catalog* lists 27 items: the retired ML-0028 is not shown. Search `camera`; filter by category *Power tools*, by loan type, by availability *On loan*. The availability filter offers only *Available*, *On loan* and *Unavailable*. There is no Reserve button. |
| 3 | **R03** | Mona's catalog has no holder information. Sign out, sign in as **Tarek**: *Holder* and *Due* columns appear. |
| 4 | **R07** | As Tarek → *Desk*. Check out `ML-0009` to `s1001` → due date 7 days later. Check out `ML-0017` (multimeter) to `l3001` → 14 days. Check out `ML-0014` (oscilloscope) to `s1001` → due 17:00 today. Check out `ML-0005` → refused, already on loan. `ML-0024` → refused, needs inspection. `ML-0028` → refused, retired. |
| 5 | **R09** | The timer starts when you type in the check-out form and shows **Last transaction: n s (target ≤ 60 s)** after confirmation. |
| 6 | **R11** | Check out `ML-0022` (drill) to `s1002` (Karim) → refused, no valid briefing for Power tools. Check out `ML-0019` (VR headset) to `s1002` → refused, no valid briefing for VR headsets (his expired). |
| 7 | **R10** | Still as Tarek → *Briefings*: record *Power tools* for Karim → accepted. Repeat the desk check-out of `ML-0022` to `s1002` → now accepted. Sign in as **Nora** → *Briefings*: recording is refused (not designated). Sign in as **Ms. Okafor**: she can record. |
| 8 | **R08** | As Tarek → *Desk → Check-in*: choose a loan, condition **damaged** → the item becomes *Unavailable* and appears in the *Inspection list*; click **Inspected — clear flag** → available again. Check in another as **good** → available at once. |
| 9 | **R16** | Sign in as **Mr. Richter** → *Inventory*. In *Add an item* keep tag `ML-0029`, enter name *Prusa 3D Printer Kit*, category *Other*, loan type *in-makerspace only*, finance asset number `FIN-2026-0101` → added; the *Catalog* shows it as *Available*. Tarek and the borrowers have no *Inventory* view. |
| 10 | **R17** | Try to add another item with tag `ML-0005` → refused, the message names the Raspberry Pi kit. Try tag `ML-0030` with finance number `FIN-2024-3007` → refused, names the Arduino kit. Try tag `ML-0028` → refused: it belongs to a retired item. |
| 11 | **R18** | Click **Edit** on `ML-0008` (ESP32 kit). The asset tag field is read-only. Change the category to *Measuring instruments* and save; in the *Catalog* the item now appears under that category. |
| 12 | **R19** | Back in *Inventory*: choose reason *disposed* for `ML-0025` (soldering station) and click **Retire** → it leaves the catalog; the desk now refuses `ML-0025`. Choose *lost* for `ML-0005` (Lena's loan, 5 days overdue) → refused, the loan is not presumed lost. Choose *broken beyond repair* for `ML-0016` (Dr. Klein, presumed lost) → refused; choose *lost* → retired, and the loan is written off. |
| 13 | **R20** | The *Change log* lists the seeded retirement of ML-0028 and your addition, edit and two retirements, with date, person and the values before and after. It has no edit or delete controls. |
| 14 | **R21** | Click **Export for finance register** → a CSV with one row per item (29), including the three retired items with date and reason. |
| 15 | **R13** | Sign in as **Mona** → *Notifications*: no reminder yet. Click **+6 hours** → a reminder for the Arduino kit due in 30 h. Use **+1 day**, then **+6 hours** (the Arduino loan is now overdue) → an overdue notice for it. **+7 days** → two more for it (every 3 days). Mona also gets notices for the oscilloscope from step 4, which was due at 17:00. Dr. Klein's written-off loan gets no further notices. |
| 16 | **R14** | As **Tarek** or **Mr. Richter** → *Overdue*: Lena is listed with her full days overdue (13 after step 15). Click **+1 day**: she passes 14 days, is flagged **presumed lost**, and the manager gets a notification. Dr. Klein's loan is no longer listed, because it was written off in step 12. |
| 17 | **R15** | As **Mr. Richter** → *Reports*: loans per category, % returned late, damaged/incomplete, presumed-lost items and the items retired in the period, with finance asset numbers. Change the period; click **Download CSV**. |
| 18 | **R02** | Open the app in two tabs. Tab 1: Mona, *Catalog*, search `ML-0020`. Tab 2: Tarek, *Desk*, check out `ML-0020` to `l3001`. Tab 1 shows *On loan* within 2–5 seconds (the *Live · last synced* label). |

## Automated check (optional)
Every scenario above was also run in a headless browser (81 checks, all passing), and the demo script was run once from top to bottom without a reset. The page exposes `window.ML` for such scripts; the UI itself does not use it.

## Limits of the prototype (by design)
- Sign-in, e-mail and the finance export are **simulated** (R12, R13, R21; Section 3.3 of the SRS describes the real interfaces). The export is a file download; MakerLoan does not write to the finance register (assumption A8).
- Data lives in the browser only; there is no server, so "real-time" works between tabs of one browser.
- 28 seeded items stand in for the ~300 of the real inventory (SRS assumption A1).
- A disabled university account (R12) cannot be shown, because sign-in is simulated.
- The assistants designated for briefings are fixed in the demo data (SRS Appendix C, T8).
- Reservations (deleted F2) and the features deferred in SRS Appendix C (loan limits, overdue blocking, fines) are intentionally absent.

## Files
- `index.html` — page shell and the demo controls
- `styles.css` — styling and the requirement-tag overlay
- `app.js` — business rules, data, all views and behaviour
