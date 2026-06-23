---
name: ux-weekly-metrics
description: >
  Use this skill whenever someone wants to log, enter, or record weekly metrics for the myGLG NM App UX report.
  Triggers include: let's do weekly metrics, log this week's numbers, enter metrics, weekly report time, add a new row,
  new week metrics, or any mention of WAU, installs, retention, App Store, crash sessions, project acceptance, or
  onboarding numbers in the context of the weekly tracker. Always use this skill whenever entering weekly app metrics.
---

# UX Weekly Metrics — myGLG NM App

This skill collects raw numbers for the weekly UX metrics report, calculates % changes, and outputs a single copy-paste-ready tab-separated row for the Excel tracker.

---

## Step 1 — Ask for the week

Ask: "Which week are we tracking? (e.g. Jun 2 - Jun 8)"

---

## Step 2 — Get last week's baseline

Always ask: "Do you have last week's numbers handy, or should I check if they're already saved?"

Then check memory for the most recent saved week. Tell the user what you find:
- If saved data exists: "I have [week date] saved — is that the right previous week?" If yes, use it. If no, ask them to provide it.
- If nothing is saved: "I don't have anything saved. Please share last week's numbers and I'll save them going forward."

Do not proceed without a confirmed baseline.

---

## Step 3 — Collect metrics section by section

Go section by section in order. Within each section, collect metrics in the exact order listed.

% change formula: `((this_week - last_week) / last_week) * 100`, rounded to 1 decimal place.

Direction rules:
- ↑ when value went up
- ↓ when value went down
- No arrow for static values (session frequency, territory list, star rating if unchanged)

---

### SECTION 1 — Engagement Overview

Collect manually, one by one:

1. **WAU** → `14,906 ↑ 7.7%`
2. **Session Frequency per WAU** → `3 Sessions`
3. **Platform Split** (ask iOS and Android separately) → `iOS 11,394 | Android 3,528`
4. **Installs** → `1,515 ↑ 18.6%`
5. **Organic Installs** → `691 ↑ 11.6%`

---

### SECTION 2 — Project Acceptance

Ask to upload the Fullstory CSV (Project Acceptance Flow - Conversion Rate - App - Step Breakdown).

Extract from the CSV:
- **Users**: Step 1, NM App segment
- **Conversion Rate**: Step 3 % from start of funnel (NM App)
- **Median Time to Convert**: Step 3 median time (NM App) — display as `4m 58s`
- **Drop-off Rate**: average of Step 2 drop-off % and Step 3 drop-off % (NM App)
- **Feature Revisit Rate**: returning users at Step 2 / total Step 1 users, and returning users at Step 3 / total Step 1 users
  - Format: `Accept Project: 6.51% · Confirm Project: 4.65%`
- **Drop-off in Returning Users**: Step 3 drop-off % for NM App Returning Users segment
  - Format: `28.51% (between Step 2 – Accept Project and Step 3 – Confirm Project Apply) ↓ 3.3%`

Output examples:
- Users: `7,544 ↑ 13.3%`
- Conversion Rate: `48.48% ↑ 1.8%`
- Median Time: `4m 58s ↓ 1s faster`
- Drop-off Rate: `30.36% ↓ 0.6%`
- Feature Revisit Rate: `Accept Project: 6.51% · Confirm Project: 4.65%`
- Drop-off Returning Users: `28.51% (between Step 2 – Accept Project and Step 3 – Confirm Project Apply) ↓ 3.3%`

---

### SECTION 3 — Onboarding Flow

Ask to upload the Fullstory CSV for Onboarding Flow.

Extract the same fields as Project Acceptance:
- Users, Conversion Rate, Median Time to Convert, Drop-off Rate (average across all steps)

Output examples:
- Users: `372 ↑ 10.4%`
- Conversion Rate: `2.42% ↑ 103.4%`
- Median Time: `12m 55s ↓ 3m 25s faster`
- Drop-off Rate: `45.05% ↓ 10.7%`

---

### SECTION 4 — Retention

Collect manually:

1. **Day 1** → `21.12% ↑ 7.6%`
2. **Day 7** → `18.18% ↑ 59.1%` (if unavailable early in month: `7-day metric for [Month] are not yet available`)
3. **Churn**: calculate as `100% - Day 7%` → `81.82% ↓ 6.75%`
4. **Month to Date**: ask for D1, D7, and through-date → `D1: 21.28% - D7: 15.08% (Through Jun 5.26)`

---

### SECTION 5 — App Store Performance

Collect manually:

1. **Impressions** → `9,751 ↑ 161.0%`
2. **Conversion Rate** → `15.54% ↓ 1.1%`
3. **Top Territories** (top 3 with counts) → `US (470), UK (70), India (81)`
4. **Search Downloads** → `282 ↑ 22.6%`
5. **App Star Rating** → `4.7 (Steady)` if unchanged, otherwise just the number

---

### SECTION 6 — Friction & Stability

Collect manually:

1. **Crash Sessions** — ask for count and total sessions, calculate %
   - Output: `6 (0.016% of total sessions)`

---

### SECTION 7 — Event Signals

Ask to upload screenshots from Fullstory. Each signal card shows this week, last week, and % change. Read values directly from the screenshots.

Order:
1. Push Notifications (Accept Project) → `1.9K ↑ 16.6%`
2. Deeplink (Accept Project) → `4.9K ↑ 16.5%`
3. Accept Button (Project Acceptance Flow) → `6.4K ↑ 13.6%`
4. Decline Button (Project Acceptance Flow) → `3.5K ↑ 15.1%`
5. Action Items (Button Clicks) → `7.6K ↑ 13.1%`

Format values in thousands as `1.9K`, `4.9K`, etc.

---

## Step 4 — Generate the output

Output one single tab-separated row. Include empty tabs for every blank column (UX Interpretations, Impacts placeholders). Do not skip them.

Exact column order (A through AP):

```
A: Date
B: WAU
C: Session Frequency
D: Platform Split
E: Installs
F: Organic Installs
G: [blank — UX Interpretations]
H: [blank — Impacts]
I: PA Users
J: PA Conversion Rate
K: PA Median Time to Convert
L: PA Drop-off Rate
M: PA Feature Revisit Rate
N: PA Drop-off Rate in Returning Users
O: [blank — UX Interpretations]
P: [blank — Impacts]
Q: OB Users
R: OB Conversion Rate
S: OB Median Time to Convert
T: OB Drop-off Rate
U: [blank — UX Interpretations]
V: [blank — Impacts]
W: Day 1
X: Day 7
Y: Churn
Z: Month to Date
AA: [blank — UX Interpretations]
AB: [blank — Impacts]
AC: Impressions
AD: Conversion Rates
AE: Top Territories
AF: Search Downloads
AG: App Star Rating
AH: [blank — UX Interpretations]
AI: Crash Sessions
AJ: [blank — UX Interpretations]
AK: [blank — Impacts]
AL: Push Notifications
AM: Deeplink
AN: Accept Button
AO: Decline Button
AP: Action Items
```

Paste block must have exactly 42 tab-separated values, with empty strings for blank columns.

---

## Step 5 — Save to memory

After outputting the paste block, save all this week's raw values to memory so they become next week's baseline. Save: WAU, Installs, Organic Installs, PA Users, PA Conv Rate, PA Median Time (seconds), PA Drop-off, PA Feature Revisit, PA Drop-off Returning Users, OB Users, OB Conv Rate, OB Median Time (seconds), OB Drop-off, D1, D7, Churn, Impressions, App Store Conv Rate, Search Downloads, Star Rating, Crash count + total sessions, all 5 Event Signal values.

---

## Formatting rules

- Numbers ≥ 1,000: comma separator (`13,843`)
- Event signals in thousands: K format (`2.3K`)
- Percentages: 1–2 decimal places
- Times: `5m 16s` format
- Faster = ↓, Slower = ↑ for time fields
- For drop-off: higher = worse = ↑, lower = better = ↓
- Static/no-change: no arrow
- Unavailable data: `n/a`

---

## Edge cases

- **Holiday weeks**: dips are expected; record as-is
- **Bug weeks**: record numbers as-is; note in passing if mentioned
- **Missing Day 7** early in month: use `7-day metric for [Month] are not yet available`
- **Time input formats**: accept `5m 16s`, `5:16`, `316s`, `316 seconds` — normalize to `Xm Ys` for display

---

## Step 4b — Write UX Interpretations

After collecting all data, write a UX Interpretation for each section that has one. Write these before generating the paste block.

### Style rules

- Start each point with `·` (middle dot bullet)
- One to three sentences per section max — concise, metric-grounded
- Lead with what changed, follow with what it means
- Use the actual numbers (%, counts, time deltas) — don't be vague
- No headers, no bold, no em-dashes
- Neutral, analytical tone — not cheerleading, not alarmist
- Flag anomalies only if they're meaningful (crashes, bugs, holiday context)
- Cross-reference sections when relevant (e.g. higher WAU + higher PA users = volume effect, not behavioral shift)

### What to write for each section

**Engagement Overview (col G)**
Summarize WAU trend, install quality (organic vs paid split), and platform notes if relevant.
Example: `· WAU rebounded strongly (+18%), driven by organic installs (+11.6%), suggesting improved discovery rather than paid acquisition. Platform split remains iOS-dominant.`

**Project Acceptance (col O)**
Cover conversion trend, drop-off, returning user friction, and revisit rate if notable.
Example: `· User volume and conversion improved week over week. Returning user drop-off between Accept and Confirm remains elevated at 28.51%, consistent with cross-platform behavior where users review on mobile but complete on desktop.`

**Onboarding Flow (col U)**
Cover volume, conversion quality, and where drop-off is concentrated if known.
Example: `· Onboarding entries increased (+10.4%) and conversion doubled, though it remains low overall at 2.42%. Drop-off is distributed across multiple steps, suggesting systemic friction rather than a single failure point.`

**Retention (col AA)**
Cover D1 and D7 trends, churn direction, and any cohort or seasonal context.
Example: `· Day 1 retention improved slightly and Day 7 rose significantly, though churn remains high. Early-month cohorts typically underperform — continue monitoring before drawing conclusions.`

**App Store Performance (col AH)**
Cover impressions vs conversion trade-off, search download trend, and rating.
Example: `· Impressions jumped 161%, but conversion held steady, suggesting increased visibility without a corresponding drop in intent quality. Rating unchanged at 4.7.`

**Friction & Stability (col AJ)**
Flag if crash rate is above or below the <1% benchmark. Keep it one sentence.
Example: `· With crash sessions at 0.016% of total sessions, technical stability is not a barrier to engagement.`

**Event Signals (col AQ — after Action Items)**
Summarize direction across all signals. Note if declines are volume-driven vs behavioral.
Example: `· All event signals rose 13–16%, consistent with the overall WAU increase. The pattern suggests volume-driven growth rather than a shift in user behavior.`

### Placement in the paste block

Add interpretation columns at the correct positions in the tab-separated row:
- Col G: Engagement interpretation
- Col O: Project Acceptance interpretation
- Col U: Onboarding interpretation
- Col AA: Retention interpretation
- Col AH: App Store interpretation
- Col AJ: Friction & Stability interpretation
- After col AP: Event Signals interpretation (col AQ)

Total columns becomes 43 when interpretations are included.

---

## Step 4c — Write Key Takeaways and Next Steps

Write these after all section interpretations are done. They go in the final paste block at cols AR and AS.

### Key Takeaways (col AR)

3-5 short sentences that synthesize patterns across sections. Each sentence stands alone — no bullets, no headers, no bold.

Style rules:
- One idea per sentence, plain language
- Cross-reference sections when patterns connect (e.g. WAU up + event signals up = volume effect)
- Flag what improved, what didn't, and what needs watching
- Call out seasonal or contextual factors (holidays, bugs, events) when relevant
- Do not repeat what's already in section interpretations — synthesize, don't summarize

Examples of the right tone:
- `Engagement, installs, impressions, and funnel activity all declined due to the Thanksgiving holiday, reflecting expected seasonal behavior.`
- `Project Acceptance saw lower traffic but improved conversion and faster completion, indicating no UX regression.`
- `Onboarding engagement increased slightly, though time to convert remains higher than expected.`

### Next Steps (col AS)

2-4 action-oriented bullets. Each one grounded in something the data actually flagged this week. No generic filler.

Style rules:
- Start with the action, not the context
- Be specific — name the metric, flow, or screen when relevant
- Only include steps that are directly implied by this week's data
- Do not repeat steps from previous weeks unless the issue persists

Examples:
- `Monitor post-holiday recovery to confirm volume-driven declines normalize.`
- `Investigate elevated drop-off among returning users to identify potential UX or intent mismatches.`
- `Continue tracking Project Acceptance efficiency as traffic rebounds.`

---

## Final paste block column order (full, 51 columns)

```
A: Date
B: WAU
C: Session Frequency
D: Platform Split
E: Installs
F: Organic Installs
G: UX Interpretations (Engagement)
H: [blank — Impacts]
I: PA Users
J: PA Conversion Rate
K: PA Median Time to Convert
L: PA Drop-off Rate
M: PA Feature Revisit Rate
N: PA Drop-off Rate in Returning Users
O: UX Interpretations (Project Acceptance)
P: [blank — Impacts]
Q: OB Users
R: OB Conversion Rate
S: OB Median Time to Convert
T: OB Drop-off Rate
U: UX Interpretations (Onboarding)
V: [blank — Impacts]
W: Day 1
X: Day 7
Y: Churn
Z: Month to Date
AA: UX Interpretations (Retention)
AB: [blank — Impacts]
AC: Impressions
AD: Conversion Rates
AE: Top Territories
AF: Search Downloads
AG: App Star Rating
AH: UX Interpretations (App Store)
AI: Crash Sessions
AJ: UX Interpretations (Friction & Stability)
AK: [blank — Impacts]
AL: Push Notifications
AM: Deeplink
AN: Accept Button
AO: Decline Button
AP: Action Items
AQ: UX Interpretations (Event Signals)
AR: [blank]
AS: [blank]
AT: [blank]
AU: [blank]
AV: [blank]
AW: [blank]
AX: Key Takeaways
AY: Next Steps
```

Total: 51 tab-separated values. Empty string for every blank column — do not skip tabs.
