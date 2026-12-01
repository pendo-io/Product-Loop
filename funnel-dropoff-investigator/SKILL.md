---
name: funnel-dropoff-investigator
description: >
  Investigate funnel drop-off by combining quantitative funnel analysis, session replay sampling,
  and qualitative feedback into a single diagnostic report. Use this skill ANY TIME someone wants
  to understand where users are dropping out of a flow, why conversion is low, or what's blocking
  users from completing a key journey. Trigger on phrases like "why are users dropping off",
  "investigate funnel", "where are users getting stuck", "analyse drop-off", "funnel conversion",
  "show me replays for drop-off", "what's causing low conversion", "pull replays for the worst step",
  or any request to understand a user flow or journey breakdown. Also trigger when someone shares
  a funnel name or page sequence and asks what's going wrong.
license: MIT. LICENSE has complete terms
compatibility: >
  Needs a connected Pendo data connector (such as the Pendo MCP server) that can run funnels, list
  session replays and read Listen feedback. Works in any assistant that can call that connector.
---

# Funnel Drop-off Investigator

Diagnose why users drop out of key flows by chaining three data sources — funnel metrics, session
replays, and qualitative feedback — into a single actionable report. This is the fastest way to
move from "conversion is low" to "here's why, and here's evidence."

## How this skill names tools

This skill describes each data step as a **capability**: what you need and the inputs that matter.
It does not tell you which tool to call or what its arguments are named, because connectors change
their tool names and argument shapes over time.

For every capability:

1. Look through the tools your Pendo connector exposes and pick the one whose description matches
   the capability. If another connector offers a tool with a similar name, use the Pendo connector's.
2. Read that tool's current schema before the first call. Build the arguments from the schema: its
   argument names, its nesting, its units (seconds or milliseconds), whether an end date is
   inclusive, and any cap on how many rows it returns. Check too for any default it applies when you leave an
   argument out; a default minimum can silently filter rows.
3. If the schema has no argument for something this skill asks for (a row limit, a filter), do it
   yourself on the returned rows and say so in the report.
4. If no connected tool provides a capability, skip that section, say which capability was missing,
   and carry on with the rest. Never invent a tool name or guess an argument.

The table under "Tool hints" lists the tool names that matched each capability on the date shown.
Treat it as a starting point for step 1, not as an instruction. If a hint and the live schema
disagree, the live schema wins.

## Workflow

### Step 1: Gather Context

**Ask the user:**
- Which funnel or user journey to investigate (e.g., "Trial signup", "Booking confirmation", "Onboarding")
- Time period (default: last 30 days)
- Product area or page names if known

**Get app context.** Capability: *list the subscriptions and applications this connection can
read.* Confirm the subscription and the application to investigate. If more than one fits, ask.

---

### Step 2: Run the Funnel Analysis

**Find the steps.** Capability: *find tagged pages (and optionally features) by name or meaning.*
Search for the flow the user described and keep up to 20 candidates per type.

If the user has a named Pendo funnel, use its steps directly.
If they're describing a journey rather than an existing funnel, construct the step sequence
from the pages/features found above and confirm with the user before running.

**Run the funnel.** Capability: *measure an ordered funnel of pages or features over a date range.*
Inputs that matter: the subscription and application, the ordered steps (each one's type and ID),
and the period. You need back: visitors at each step, conversion per step, and time between steps.

If the tool caps how many steps one funnel may have and the journey is longer, run overlapping
funnels (steps 1 to 3, then 3 to 5, and so on) and join them on the shared step. Say in the report
that the funnel was measured in segments.

**Identify the critical drop-off:**
- Find the step with the largest absolute visitor drop
- Calculate the step-level conversion rate for each transition
- Flag any step where conversion < 50% or drops >20% compared to the previous step

**Present a step summary to the user before continuing:**
```
Step 1 → Step 2: X visitors → Y visitors (Z% conversion)
Step 2 → Step 3: Y visitors → W visitors (V% conversion) ← ⚠️ Biggest drop
Step 3 → Step 4: ...
```

---

### Step 3: Pull Session Replays for the Critical Step

Target the step immediately **before** the biggest drop-off point — these are the sessions
where users reached the problematic moment but didn't convert.

Capability: *list session replays that include a given page, over a date range.* Inputs that matter:

- the subscription, the application and the same period (if the tool allows a shorter maximum
  range than the period, use the most recent range it allows and say so)
- the page of the critical drop-off step. If the tool has no argument named for a page, use
  whichever argument its schema offers for scoping replays to specific pages or features, and say
  in the report how the replays were scoped
- a minimum session length of 10 seconds, to filter out accidental bounces (check the unit the
  schema expects)
- a preference for lower-engagement sessions — the confused or stuck ones. If the tool can only set
  a minimum activity level, fetch what it returns and pick the least active sessions yourself. Do not go below about 5%
  activity: a session that is almost entirely idle is usually a tab left open, not a stuck user.

Keep 5 replays. If the tool caps how many replays it returns, the ones you get may all come from
the last few hours of the period rather than being spread across it. Check their start times and
say in the report which span the replays cover.

Present the replays as a numbered list with:
- Session ID / visitor ID
- Duration on page (if the tool only gives whole-session duration, show that and label it)
- Activity level
- Direct link to replay (if URL available from result)

> **Important:** Don't summarise what's in the replays — you can't watch them. Simply surface
> them with enough context for the PM to click through and watch the 3–5 most informative sessions.
> Explain what to look for: rage clicks, hesitation, repeated scrolling, form abandonment.

---

### Step 4: Pull Qualitative Feedback for the Drop-off Area

Capability: *read raw feedback items from Pendo Listen over a date range.* Inputs that matter: the
Listen subscription and the last 30 days. If the tool can search feedback by meaning or keyword,
search for the flow and the critical step's page name. Work from up to 50 items; if the tool returns fewer per
call and offers no way to get more, use what it returns and state the count.

Then filter/score feedback relevant to the funnel area:
- Match on page name, feature name, or flow keywords
- Look for sentiment patterns: confusion, friction, missing info, error states
- Prioritise verbatims that mention the specific step or page name

Surface the top 5–8 most relevant feedback items as direct quotes with source/date.

**Also run topic clustering if volume warrants it.** Capability: *cluster feedback into themes with
representative quotes*, using the same filters as above. If the tool returns themes without
quotes, take each theme's quotes from the raw items you already pulled.

---

### Step 5: Generate the Investigation Report

The report's content is fixed by the structure below. How it is delivered depends on what the
assistant you are running in can do. Use the highest level available:

1. **Live dashboard.** If you can publish a page that reads Pendo data when it is opened (a hosted
   page or canvas with access to the connector), build the report as that page: the funnel as a
   step chart, the critical step highlighted, replays as links, feedback themes as cards. Show the
   date the data was last read.
2. **Static visual.** If you can produce a rendered page or visual but it cannot fetch data itself,
   build the same layout from this run's numbers and label it as a snapshot with its date.
3. **Markdown.** Otherwise deliver the report as Markdown, in chat or as a file if the user asks
   for one.

Tell the user which level you used. Never present a snapshot as live.

If another skill or a scheduled run invoked this skill and asked for a specific format (for example
plain text to fold into a digest), return that format and skip the levels above.

#### Report Structure

```markdown
# Funnel Drop-off Investigation: [Flow Name]
**Date:** [today]  **Period:** [date range]  **App:** [app name]

## TL;DR
[2–3 sentence summary: where drop-off is worst, what the replays suggest, what feedback confirms]

## Funnel Overview

| Step | Visitors | Conversion | Drop |
|------|----------|------------|------|
| Step 1: [Name] | X | — | — |
| Step 2: [Name] | Y | Z% | -N |
| ⚠️ Step 3: [Name] | W | V% | -M ← Critical |
| Step 4: [Name] | ... | | |

**Critical drop-off:** Step 2 → Step 3 loses the most users (N visitors, V% conversion)

## Session Replays — What to Watch

These 5 sessions show users who reached [critical step] but didn't complete it.
Look for: rage clicks, repeated scrolling, hesitation before CTA, form errors.

1. [Visitor/Session ID] — [X]s on page (or session length, labelled), [activity level] — [link or ID]
2. ...

**What to look for in these sessions:**
- [Specific UI element or CTA name] — did users find it?
- [Form field or input] — were there errors or abandonment?
- [Navigation pattern] — did users go back or exit?

## Qualitative Feedback — What Users Are Saying

**Top themes from [N] feedback items in this area:**

### Theme 1: [Theme name] ([N] mentions)
> "[Representative verbatim quote]" — [Source, Date]
> "[Second quote if strong]"

### Theme 2: [Theme name] ([N] mentions)
> "[Representative verbatim quote]"

[Repeat for 3–5 themes]

## Hypotheses

Based on the funnel data, replays, and feedback, the most likely causes of drop-off are:

1. **[Hypothesis 1]** — Supported by: [data point / feedback theme]
2. **[Hypothesis 2]** — Supported by: [data point / feedback theme]
3. **[Hypothesis 3]** — Supported by: [data point / feedback theme]

## Recommended Next Steps

| Action | Priority | Owner |
|--------|----------|-------|
| [e.g. Watch 5 replays at step X] | High | PM |
| [e.g. Add tooltip/guide at step X] | High | Design |
| [e.g. A/B test CTA copy] | Medium | PM/Eng |
| [e.g. Add NPS/feedback prompt at drop-off step] | Medium | PM |
```

---

### Step 6: Present the Report

Share the report at the level chosen in Step 5.

Summarise in chat:
- The single biggest drop-off step and its conversion rate
- The #1 replay signal to investigate
- The dominant feedback theme
- Your top hypothesis for what's causing the drop

---

## Tool hints

Names that matched each capability on the Pendo MCP server in **December 2026**. They may have changed
since. Find the tool by its description and read its schema, as described in "How this skill names
tools".

| Capability | Tool name on that date | Things the schema said then |
|---|---|---|
| List subscriptions and applications | `listAllApplications` | Takes no subscription argument |
| Find pages or features by name or meaning | `listPagesFeaturesAndEvents` | One type per call; a search term needs a search type with it |
| Measure an ordered funnel | `queryFunnel` | 2 to 3 steps per funnel; dates go in one date-range object |
| List session replays for a page | `sessionReplayList` | Minimum duration in milliseconds; at most 31 days and 50 replays (the most recent ones); activity filter is a minimum only; a page is passed as an inline entity group, and an unknown ID is rejected |
| Read raw Listen feedback | `getFeedbackItems` | Dates go inside a filters object; end date is exclusive; at most 30 items |
| Cluster feedback into themes | `generateFeedbackTopics` | Same filters object |

---

## Error Handling

- **Funnel has no data**: Check date range — widen if needed. Confirm page IDs are correct.
- **A call is rejected for its arguments**: Re-read that tool's schema, rebuild the arguments from it, and retry once. If it fails again, report the error text and skip that section.
- **No replays returned**: Widen date range, lower the minimum session length, or lower the minimum activity level.
- **No relevant feedback**: Run without page filter to get broader feedback pool, then manually filter for relevance.
- **Can't resolve page names**: Show IDs and ask user to confirm which pages map to which funnel steps.
- **Funnel steps are unclear**: Present the candidate pages you found and ask user to confirm the sequence before running.
