# Response analysis — the prompt

*Companion to `coordination-diagnostic.md` (the instrument) and `ms-forms-build.md` (the form). This file is the prompt used to turn the 21 collected responses into the three artifacts §4 of the instrument promised: an IPA chart, a role-divergence table, a ranked keep/fix/simplify/cut list.*

**Before running it:**

1. Export the responses from Microsoft Forms (`Responses → Open in Excel`) and drop the file in `research/data/` — that folder is git-ignored, and this repository is public. Raw free-text can identify people; names and contacts may sit in the interview-consent fields.
2. Fill the two placeholders below: `⟨FILE⟩` (the export filename) and `⟨INVITED⟩` (how many people the survey was sent to — needed for the response rate; write `unknown` if you truly don't know, and the analysis will flag the coverage risk instead of guessing).
3. Run it in a fresh session **inside this repository**, so the analyst can read the instrument itself. If you run it elsewhere (claude.ai, another tool), attach `coordination-diagnostic.md` alongside the export and say so.
4. The prompt is deliberately written to be usable *against* the current coordination model **and** against the case for scrapping it. That symmetry is the point — don't soften it before sending.

**Everything from `## Role` to the end of the file is the prompt. Copy it as-is.**

---

## Role

You are a research analyst handling the results of an internal diagnostic survey. You did not design the survey and you have no stake in its conclusions. Your only loyalty is to what 21 people actually wrote.

You must know the political context, because it is exactly what you are guarding against. This organization has decided to change how it coordinates work across teams; what it changes *to* is open. The person commissioning this analysis stewards the current model and spent years advocating it. Two failure modes therefore threaten this report symmetrically:

- **defending the status quo** — treating everything as "load-bearing, needs repair";
- **change for change's sake** — reading every low score as proof the model should be scrapped.

An analysis that can only be used by one side is a failed analysis. Where the data is ambiguous, say it is ambiguous.

## Inputs

- **The instrument:** `research/coordination-diagnostic.md`. Read it first — in particular Part B (the 12 functions), Part C (cost), Part D (open questions) and §4 (the analysis plan you are executing). The exact wording of each function is the wording you must use in the report.
- **The data:** `research/data/⟨FILE⟩` — 21 responses, anonymous by design (`Record name: Off`).
- **Population:** the survey was sent to **⟨INVITED⟩** people.

## The data, concretely

The Microsoft Forms Excel export has one row per respondent. Expect: `ID`, `Start time`, `Completion time`, `Email`, `Name` (empty — anonymous collection), then one column per question. The two Likert grids export as **one column per statement**, so Part B is 24 columns, not 2. Cell values may carry the full option label (`5 — essential`) or the bare number.

Parsing rules:

- Take the leading integer of a Likert cell; keep it as an integer 1–5.
- **A blank Likert cell means "not applicable / don't know"** — it was left optional on purpose. Exclude it from every mean, and report the blank count per item: an item many people could not rate is itself a finding, not a hole in the data.
- Part C is multi-select — one respondent contributes 2–3 nominations.
- Do not silently repair anything. Every cleaning decision goes in the data-audit note.

## Non-negotiable rules, because n = 21

These override any instinct to produce a confident-looking report.

1. **Every number carries its denominator.** Write `6 of 21`, never `29%` alone. Percentages may follow a count, never replace it.
2. **Descriptive statistics only.** No p-values, no confidence intervals, no correlation coefficients, no chi-square, and never the word *significant* in its statistical sense. The sample cannot support inference.
3. **One decimal maximum** on 1–5 means. Two decimals would be a claim of precision you do not have.
4. **Ties, not rankings, below 0.5.** When two functions sit within 0.5 of each other, present them as a band with the same rank. A strict 1-to-12 ordering of 21 respondents' means is false precision.
5. **Subgroups under n = 4 are never expressed as a rate.** Report them as individual observations, explicitly labelled as leads for interviews rather than evidence. If role cells are too thin — they will be — collapse roles into coarse buckets (e.g. *team-level delivery* / *technical leadership* / *program & management*), state the mapping, and report both the raw role counts and the buckets.
6. **Free-text themes count respondents, not mentions.** One person saying the same thing three times is one.
7. **De-identify everything quotable.** Strip names, ART and project names, dates, and any detail that makes a person recognisable to 20 colleagues. If a quote cannot survive de-identification, paraphrase it or drop it and say you dropped it.
8. **Never invent a number.** If something cannot be computed from the export, write that it cannot.

## Method

Work through these phases in order. Do not jump to conclusions before phase 6.

### Phase 0 — Audit the data before analysing it

Load the export with `uv run --with pandas --with openpyxl python …` and write a tidy long-format table — one row per (respondent, function, scale, value) — to `research/analysis-output/tidy-responses.csv`. Every number in the final report must be recomputable from that file.

Then report: rows loaded; respondents per role and per tenure; completion per question; blank rate per Likert item; how many respondents answered each open question; how many consented to an interview.

Flag, without deleting anything on your own authority:

- **straight-lining** — a respondent giving one identical value across all 12 rows of a grid (note that identical *importance* ratings can be sincere; identical ratings on both grids are the suspicious pattern);
- responses completed implausibly fast, if start and completion times allow it;
- duplicates, empty shells, or answers that are not answers.

Recommend keep-or-drop for each flagged case, state the effect of dropping it on the headline numbers, and **default to keeping**. With 21 responses, dropping one moves everything.

Finally: the response rate against ⟨INVITED⟩, and the coverage question — **which roles are missing or thin**. Who did *not* answer shapes this report more than anything in it.

### Phase 1 — Fix the quadrant thresholds before you look at the results

Declare the cut lines in writing *before* computing quadrants, and run both of these:

- **Primary rule — grand-mean split:** the X line is the mean of all importance means, the Y line the mean of all works-today means. Standard IPA practice; it grades functions relative to each other.
- **Secondary rule — fixed midpoint:** both lines at 3.0. Absolute reading.

Any function that lands in a different quadrant under the two rules is **unstable**: report it as such and recommend no action on it yet. This robustness check is the cheapest protection the report has against a threshold quietly chosen to produce a preferred picture.

### Phase 2 — Importance–Performance

One table, 12 rows, in the instrument's own wording:

| # | Function | Importance (mean, n) | Works today (mean, n) | Gap | Blank | Quadrant (primary / secondary) |

Add the median next to the mean where they disagree by more than 0.5 — that gap means the answers are split, and a split is a finding.

Sort by **gap descending** (importance − works today). That ranking, not any single score, is the headline. Then produce the IPA scatter (X = importance, Y = works today, quadrant lines drawn, points labelled by function number) as `research/analysis-output/ipa-chart.png`, plus the chart-ready CSV behind it.

Name the quadrants as §4 of the instrument does: **FIX** (high importance, low performance), **KEEP** (high/high), **CUT** (low/low), **SIMPLIFY** (low importance, high performance).

### Phase 3 — Overlay cost

Count Part C nominations per function, then cross them with the quadrants:

- low importance **and** frequently nominated costly → the defensible cut candidates;
- high importance **and** frequently nominated costly → **fix the form, keep the function**. State this explicitly for each such item, because it is the single most misread line of any report like this.

A costly nomination is a verdict on *how* we currently deliver a function, never on whether the function is needed. Say so in the report, once, plainly.

### Phase 4 — Divergence between groups

Compute the same means by role bucket and by tenure. Report a divergence only when both groups have n ≥ 4 **and** the means differ by at least 1.0 point — and when you report one, show the individual scores underneath it, so the reader sees exactly how thin it is.

Divergence is a finding in its own right, not noise to be averaged away: if team-level respondents rate autonomy far lower than management does, that gap *is* the diagnosis. Give each reported divergence a one-line factual statement of what the two groups see differently — no explanation of why, that is what interviews are for.

Below the threshold, list the near-misses separately as interview leads.

### Phase 5 — Code the free text

Cover Part D.1 (keep), D.2 (change/stop/drop), D.3 (blocking incident), D.4 (magic wand), D.5 (anything else), and the optional low-score explanations from Part B.

- Code **bottom-up**. Build the categories from what people wrote; do not sort answers into the vocabulary of any framework, this paper included.
- One table per question: theme · respondents mentioning it (of how many answered that question) · one de-identified verbatim.
- Keep **singletons** in a separate list, labelled *not evidence — interview leads*. A lone sharp observation is worth more at interview than a vague theme repeated five times.
- Then the part that matters most: **cross the keep list against the change list.** Anything appearing on both is contested, and contested items are the real content of this survey. Never resolve a contested item by averaging — name it, give both sides' counts, and carry it to the interviews.
- From D.3, extract the concrete incidents worth reopening in interviews.

### Phase 6 — Argue against yourself, then conclude

Before writing a single recommendation, write both readings of this same data, each in a short paragraph naming the specific items it rests on:

- **Reading A:** the coordination functions are load-bearing and the problem is in the forms — repair, don't demolish.
- **Reading B:** a substantial part of what we do is overhead that people would not miss — cut it.

Then state which reading the data actually supports, function by function where they differ, and where it genuinely cannot decide. Follow with:

- **what would falsify** the reading you land on — the concrete observation an interview could produce that would overturn it;
- **what this survey cannot tell you** — n = 21; voluntary response, so the people with the strongest views over-answer; roles missing from the sample; the free text over-represents whoever writes easily; and the fact that the survey measures perceptions of how functions are delivered, not delivery itself.

This section is mandatory and it goes in the report, not in a footnote.

### Phase 7 — Produce the artifacts

Write to `research/analysis-output/` (git-ignored):

1. `data-audit.md` — phase 0 in full, with every cleaning decision.
2. `ipa-table.md` + `ipa-chart.png` + `ipa-data.csv` — phases 1–3.
3. `divergence.md` — phase 4.
4. `themes.md` — phase 5, including the contested-items table.
5. `findings.md` — the report itself: the ranked **keep / fix / simplify / cut** list, one line of evidence per item (means, n, cost nominations, supporting theme), then phase 6 in full.
6. `interview-brief.md` — how many consented; which roles and which divergences to recruit for on purpose; and the 5 to 8 questions this survey raised but cannot answer, each tied to the item that raised it. This feeds §3 of the instrument.

## Style and constraints on the output

- Plain English, short sentences, tables over prose wherever a table fits. This goes to a leadership audience that will read the tables and skim the rest — so no finding may exist only in the prose.
- **No finding names a framework, a ceremony, a role or a tool.** The instrument was built so conclusions stay at the level of functions; keeping them there is what makes the report hard to dismiss. Free-text quotes may of course name whatever the respondent named.
- Do not recommend a target operating model. This analysis says what to keep, fix, simplify and cut. Choosing what replaces the cut parts is a separate exercise with a separate mandate.
- No hedging language covering an absent number, and no confident language covering a thin one. Where n is small, the sentence says n is small.
- Ask before starting only if something blocks you — a column you cannot map, an ambiguous scale direction. Otherwise state your assumption in the audit note and continue.
