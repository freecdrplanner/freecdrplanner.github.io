# Free CDR Credits Planner

Live site: https://freecdrplanner.github.io

A free web app for RDs and DTRs. It lists free, CDR-approved self-study courses (podcasts, webinars and online courses), links straight to each one, and helps people track their CPEUs and the ethics or health equity credit for their CDR cycle.

Independent project. Not affiliated with or sponsored by CDR or the Academy of Nutrition and Dietetics.

## Rules for this project

- **Always free.** Every course listed must be free. If a course starts charging, remove it.
- **Direct links only.** Each course links straight to its own page (and its quiz, if separate). Never to a search page.
- **CDR-approved self-study only** (CDR activity type 741, which has no cap on credits).
- **No user data.** No sign-ups, accounts, analytics, trackers, ads, cookies or third-party fonts. Each visitor's list is saved only in their own browser (localStorage).
- Keep the look sleek and professional. Don't change the design unless the owner asks.

## How it works

The whole app is one file: `index.html` (HTML, CSS and JavaScript together). GitHub Pages publishes it from the `main` branch, root folder. Any change pushed to `main` goes live in a minute or two.

### Where the course data lives (inside index.html)

| Name | What it holds |
|---|---|
| `C` | Base list: Sound Bites podcast episodes and Abbott courses |
| `CDRRAW` | Rows from CDR's free course list: `number|providerIndex|cpeu|expiry yyyymmdd|flag|title` (flag E = ethics, H = health equity) |
| `CDRP` | Provider names, referenced by index in `CDRRAW` |
| `DIRECT` | CDR number → [course link, optional quiz link]. A `CDRRAW` course only shows if it has a `DIRECT` entry (Abbott courses excepted) |
| `ANHIRAW` | Abbott course title key → Abbott course ID |
| `LINKFIX` | Course id → replacement link |
| `PROVFIX` | CDR number → corrected provider name |
| `FEATIDS` | Ids of featured courses |
| `WEB` | Providers labeled as "webinar" |

Expired courses hide themselves automatically based on their expiry date.

### Saved progress

Saved in the visitor's browser under the key `cdr-planner-v1`. The Save tab shows a backup code (starts with `CDR1-`) so people can move their list to another device. Don't rename the key or progress will be lost for everyone.

## Monthly upkeep

1. Check every course and quiz link still loads and is still free.
2. Fix moved links (`LINKFIX` / `DIRECT`) or remove courses that are gone or no longer free. Never guess a link you haven't opened.
3. Add new free Sound Bites CEU episodes (soundbitesrd.com).
4. Compare with CDR's current list of free/complimentary CPEU activities (cdrnet.org) and add new ones that have a free, direct course page.
5. Test the page, then commit to `main` with a short message like "Monthly link check January 2027".

## CDR rules used in the app

- RD: 75 CPEUs per 5-year cycle. DTR: 50 CPEUs. Both include at least 1 CPEU in ethics or health equity.
- Activities must be completed by May 31 of the cycle's last year (the app shows only this date).
- Certificates aren't uploaded unless CDR picks your log for audit, so users should keep them.

Check cdrnet.org for any changes to these rules.
