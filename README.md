# NUS Degree Planner

## What's different from the original

This is a fork of [LucasChen1108/nus-degree-planner](https://github.com/LucasChen1108/nus-degree-planner) (via [kin-chong](https://github.com/kin-chong/nus-degree-planner)). On top of the original it adds:

- **Exempted credits:** enter polytechnic or A-level credit as a bulk number of Unrestricted Elective units that count as completed
- **Exempted modules:** mark specific courses as exempted. They count as completed toward the requirement they match, satisfy prerequisites from your first semester, and take no semester slot. Drag courses in or out of the section
- **Exemptions with or without credit:** a "Credit awarded" option. Exemptions without credit only satisfy prerequisites and add no units
- **Intake year picker:** choose your intake (AY2021/22 to AY2026/27). It is saved with your plan, shown in the header, and flags programmes whose requirements were written for other cohorts. Requirements are not yet different per intake, but programmes can now carry cohort-specific overrides
- **Economics minor:** MA1521, ST3131 and the rest of the EC-recognised course list count automatically toward the minor's capped 4-unit EC-recognised slot, and can also count toward your major
- **Focus-area chips & specialisation filtering:** one-click primary-module chips for every CS focus area you are tracking and on each focus-area specialisation card; narrows Breadth & Depth tracking and elective "Ideas" to picked specialisations, places CS focus-area cards directly under Breadth & Depth, and tracks the level-4000 primary slot explicitly
- **Requirement card highlighting:** click any requirement card (or press Enter/Space on its title; Esc to clear) to keep the card and every course in your plan that belongs to it highlighted
- **Light / dark theme switch:** animated toggle in the header that follows your OS theme until changed, remembers your choice before first paint (no flash), and uses WCAG AA contrast colours and themed scrollbars
- **Multi-year NUSMods catalog & live unit sync:** merges the current academic year with the 2 preceding years from NUSMods (plus built-in fallbacks) so Special Term, biennial, and prior-AY courses (such as `CP3200`, `CP3202`, and `CP3110`) remain searchable and fetch details/offered semesters from the year they were offered; live NUSMods unit counts also override stale saved values unless edited by hand
- **Automated requirement-source checks:** weekly GitHub Actions bot (`scripts/check-requirements.mjs` and `.github/workflows/check-requirements.yml`) that monitors source pages and NUSMods codes, annotates diffs with NUSMods and `programmes.js` context, ignores `AY\d{4}` year labels, and preserves baselines on bot-challenge responses
- **UI & layout fixes:** the "Missing" badge no longer renders as a stretched disc, the `pl` (planned) counter in card headers stays on one line, and the edit-course dialog prevents narrow-grid layout overflow

A free, single-page 4-year degree planner for NUS students.

- **56 majors across 5 faculties:**
  - **Computing:** Computer Science, Artificial Intelligence, Business Analytics, Business AI Systems, Information Security
  - **Science (CHS):** Chemistry, Life Sciences, Mathematics, Physics, Statistics, Data Science & Analytics, Quantitative Finance, Food Science & Technology, Pharmaceutical Science, Data Science & Economics
  - **Arts & Social Sciences (CHS):** Economics, Psychology, Political Science, History, Philosophy, Philosophy Politics & Economics (PPE), Sociology, Anthropology, Chinese Language, Chinese Studies, Communications & New Media, English Language & Linguistics, English Literature, Geography, Global Studies, Japanese Studies, Malay Studies, Social Work, South Asian Studies, Southeast Asian Studies, Theatre & Performance Studies
  - **Engineering (CDE):** Biomedical, Mechanical, Environmental & Sustainability, Materials Science, Industrial & Systems, Electrical, Computer, Engineering Science, Chemical, Civil, Robotics & Machine Intelligence
  - **Business:** Finance, Marketing, Leadership & Human Capital Management, Operations & Supply Chain, Business Analytics, Business Economics, Innovation & Entrepreneurship, Accountancy, Real Estate
  - **Any other programme:** enter your own requirement groups with the Custom programme option
- **Residential colleges:** UTCP (Tembusu, CAPT, RC4, Acacia), Ridge View and NUS College courses count toward the requirements they replace for your faculty
- **31 second majors:** Mathematics, Statistics, Quantitative Finance, Economics, Management, Computer Science, Business Analytics, Information Security, Life Sciences, Public Health, and 21 CHS Arts & Science subjects
- **32 minors (up to three):** Mathematics, Statistics, Economics, Artificial Intelligence, Computer Science, Business Analytics, Information Security, Interactive Media Development, Life Sciences, Public Health, Management, and 21 CHS Arts & Science subjects
- **Specialisations:** CS focus areas, Business Analytics, Business AI Systems, Mathematics, Life Sciences, Economics and Electrical Engineering specialisations, with their own sample plans. Pick more than one if you plan to do several; leave them all unticked for the general sample plan
- **Double degrees:** the specially designed NUS double degrees plus ad hoc combinations. Adds the second degree's requirements, a 5th year and the 200-unit / 32-unit double-counting checks
- Plan Semester 1, Semester 2 and Special Terms for 4 years (5 for a double degree), and drag courses between terms
- Mark your current semester (or any course) as in progress, so you can see what you've completed, what you're taking now and what's still planned
- Tick courses as completed and watch every requirement group fill up: pillars, ID/CD, foundations, breadth & depth, focus areas, level-4000 units, Industry Experience and UE overflow. Click any requirement card to highlight its matching courses in your plan
- Sharing limits for second majors (16 units) and minors (8 units), plus a warning when a course would be counted three times
- Live course data from the [NUSMods API](https://api.nusmods.com/v2/): merges the latest 3 academic years (with built-in fallbacks) for every course code, title and unit value, plus offered semesters and prerequisite warnings
- No account and no server. Your plan stays in your browser (Export/Import to back it up)

> Unofficial tool. Not affiliated with or endorsed by NUS. Requirements change by intake year, so always confirm with your EduRec degree audit.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: layout, requirement engine, drag and drop, NUSMods connection |
| `programmes.js` | Requirement data for every major, second major, minor and residential college, with links to the official sources. Majors marked `simplified` match electives by course prefix |
| `scripts/check-requirements.mjs` | Checks whether `programmes.js` may be out of date (see below). Never edits it |
| `scripts/source-hashes.json` | Baseline for that check: the course codes and unit counts last seen on each source page |
| `scripts/known-missing-codes.json` | Course codes in `programmes.js` already known to be missing from NUSMods, so the check only reports new ones |
| `.github/workflows/check-requirements.yml` | The weekly bot that runs the check and opens a pull request when something changed |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Keeping requirements up to date

Course data (codes, titles, units, prerequisites, offered semesters) is live from NUSMods and cached in the browser: the merged 3-year module list for 7 days, per-course details for 3. Degree requirements are not available from any API, so they are written by hand in `programmes.js`. To spot when they drift:

```
node scripts/check-requirements.mjs                        # compare with the saved baseline (Node 18+)
node scripts/check-requirements.mjs --update               # after updating programmes.js, save a new baseline
node scripts/check-requirements.mjs --baseline path.json   # compare against an alternate baseline file
```

It reports source pages whose course codes or unit counts changed (annotating added and removed codes with their NUSMods status and `programmes.js` usage, and noting when all removed codes are still offered on NUSMods—often a page rewording rather than a removed requirement), pages that no longer load, and course codes in `programmes.js` that no longer exist in NUSMods for the last three academic years. Academic-year labels (`AY\d{4}`) are excluded, and bot-challenge or unexpectedly empty responses are reported as unreachable without overwriting saved baselines. It exits with code 1 when it finds something. A GitHub Actions workflow (`.github/workflows/check-requirements.yml`) runs this every Monday and can be started by hand from the Actions tab. When something changed it opens a single pull request on the `bot/requirements-check` branch (requiring **Settings → Actions → General → Workflow permissions → Allow GitHub Actions to create and approve pull requests** on the repository) that refreshes the baseline files and lists what changed in the description. It never edits `programmes.js`: update that on the PR branch before merging, because merging only accepts the new baseline. Course codes already known to be missing are kept in `scripts/known-missing-codes.json` so they are not reported every week.

Some source pages are landing pages, JavaScript-rendered, or protected by bot challenges, so changes on those cannot always be detected automatically; check them manually each semester.

## Adding or fixing a programme

Found a wrong requirement? [Open an issue](https://github.com/New-President/nus-degree-planner/issues).


Every programme lives in `programmes.js` as a list of requirement groups. The comment at the top of that file explains the format:

```js
{k:"math", name:"Mathematics & Sciences", short:"Math", units:12, reqs:[
  {label:"MA1521 Calculus for Computing", any:["MA1521"]},
  {label:"MA1522 Linear Algebra for Computing", any:["MA1522"]},
  {label:"ST2334 Probability and Statistics", any:["ST2334"]}]}
```

Patterns: `CS2040S` exact code, `GEC%` any code starting with GEC, `MA32xx` any digits, `CS[3-9]%` level 3000+, `!ST328%` exclude, `@ID` / `@CD` tagged courses, `@4+` level 4000 or higher.

How courses are counted:
1. Each course fills the first matching required slot.
2. Leftover courses fill elective pools, respecting caps such as "at most 12 units of Industry Experience".
3. Anything else overflows to Unrestricted Electives.
4. A repair step swaps courses between a pool and UE so rules like "12 units at level 4000" are met, the way a degree audit would count them.

Second majors and minors are counted the same way, preferring courses that don't already count for your major, so sharing stays within the limit.

## Run locally

Open `index.html` in a browser. There's no build step.

## Deploy on GitHub Pages

1. Push these files to the root of a public GitHub repository.
2. Go to **Settings → Pages**, set Source to **Deploy from a branch**, choose **main** and **/ (root)**, and save.
3. The site goes live at `https://<username>.github.io/<repository>/` and redeploys on every push.
