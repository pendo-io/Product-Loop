---
name: friction-finder
description: >
  Find where friction lives in a Pendo application by combining rage clicks, error clicks,
  dead clicks, and u-turns (page-level) with recent feedback flagged as a bug/product issue
  into a single ranked friction report. Use this skill ANY TIME someone wants to know where
  users are struggling, hitting bugs, or getting frustrated in an app — even if they only
  name one signal (e.g. "just show me rage clicks"). Trigger on phrases like "friction
  finder", "bug radar", "where's the friction", "where are users struggling", "find the
  friction", "rage clicks this month", "u-turns", "dead clicks", "frustration signals",
  "what's broken in my app", "show me bugs from feedback", "top pain points", "where is my
  app frustrating users", or any request to scan an app for usability/bug friction. Make sure
  to use this skill whenever click-frustration or bug-feedback data would answer the
  question, even if the user doesn't use the words "friction" or "bug" explicitly.
license: MIT. LICENSE has complete terms
compatibility: >
  Needs a connected Pendo data connector (such as the Pendo MCP server) that can rank pages and
  features by usage and frustration counts, read Listen feedback and list session replays. Works
  in any assistant that can call that connector.
---

# Friction Finder

Rank the pages and features in an application by real frustration signal (rage clicks, error
clicks, dead clicks, u-turns), cross-reference with recent feedback tagged as a bug/product
issue, and pull a few session replays as evidence — producing a single "here's where the
friction is, and why" report.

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

## When to use

- A PM wants a general sweep of "what's frustrating users" without a specific hypothesis
- Prepping for sprint planning / bug triage and want data-backed candidates
- Someone asks about rage clicks, dead clicks, error clicks, or u-turns for an app
- Cross-referencing frustration signals against reported bugs to confirm they're the same problem

This is the general-purpose "where does it hurt" sweep. If the user already knows the specific
funnel/flow that's broken, prefer `funnel-dropoff-investigator` instead — that skill is for a
single named journey. Friction Finder is for scanning an entire app with no prior hypothesis.

## Usage

```
/friction-finder <app or product area>
/friction-finder <app> last 14 days
```

If no app/product area is named, ask which one before proceeding. Default lookback window is
**30 days** when the user doesn't specify one.

---

## Workflow

### Step 1: Get app context

**Get app context.** Capability: *list the subscriptions and applications this connection can
read.* Confirm the subscription and the application to scan. If the user already named an app
earlier in the conversation, use it. If more than one fits, ask.

If the user named a product area rather than an app, capability: *find tagged pages and features
by name or meaning.* Search for the area and keep the matching pages and features, so Step 2 can be
scoped to that area's entities.

### Step 2: Rank pages and features by frustration signal

Capability: *rank pages or features over a date range by usage and frustration counts.* Inputs
that matter: the subscription and application, the type of entity (page, then feature), the period
(last 30 days, or what the user specified), the metric to sort by, descending order, and the top 10
rows. You need back, per entity: rage clicks, error clicks, dead clicks, and, for pages only,
u-turns, alongside normal usage (events, visitors, accounts).

Run it once per signal so the true top offenders surface (a single events-sorted call can bury a
high-rage-click, low-traffic page):

- **Pages:** sort by rage clicks, then rerun sorting by error clicks, dead clicks, and u-turns.
- **Features:** sort by rage clicks, then rerun sorting by error clicks and dead clicks. Features
  have no u-turn metric.

That's up to 7 calls (4 for pages, 3 for features). Check the schema for how the period is
expressed (a relative window or absolute dates, and whether today is included) and for the largest
number of rows it returns. If you scoped to a product area in Step 1, use whichever argument the
schema offers for limiting the ranking to those entities, or filter the returned rows yourself and
say so.

Merge results into one table per entity, keeping every frustration count even if the entity was
only surfaced under one signal's sort.

**Set aside catch-all pages.** Some tagged pages are groupings that cover most of the application:
the name or URL rule says so (for example "All pages"), or the page's visitor count is close to the
application's total. They collect every signal and never point at one screen. Leave them out of the
ranking, and list them below the ranking in the report as set aside, with the reason.

**Compute a friction score per entity** to rank overall (weights are a judgment call, not exact):

```
frictionScore = (rageClicks × 3) + (errorClicks × 2) + (deadClicks × 1) + (uTurns × 1)
```

Sort all entities by `frictionScore` descending. Take the top 5–8 as the "hot spots."

### Step 3: Pull recent feedback flagged as a bug

Capability: *read distilled feedback insights from Pendo Listen over a date range.* Inputs that
matter: the Listen subscription, the same window as Step 2, the application, and the feedback type
for bugs and product issues (check the schema for the exact value it uses for that type). Check
whether the end date is inclusive. If volume is high, use the capability *cluster feedback into
themes* with the same filters instead.

Match feedback items against the hot-spot pages/features from Step 2 by name or keyword —
flag any overlap explicitly ("this page's rage clicks are corroborated by N bug reports").
Also surface bug feedback that *doesn't* match any hot-spot entity — that's a friction signal
Step 2 wouldn't have caught on its own (e.g. a backend/data bug with no distinct click pattern).

If there are 5+ matching feedback items for a single hot spot, run the clustering capability again
to group them into a theme rather than listing every item. If the schema has no way to scope
feedback to one page or feature, scope it as closely as the schema allows (for example by a search
term or a product area) and match the entity yourself on the returned rows. If the tool returns
themes without quotes, take each theme's quotes from the insights or raw feedback you already
pulled.

### Step 4: Pull evidence replays for the top 2–3 hot spots

Capability: *list session replays that include a given page or feature, over a date range.* Inputs
that matter:

- the subscription, the application and the same window as Step 2 (if the tool allows a shorter
  maximum range than the window, use the most recent range it allows and say so)
- the top hot-spot entity, as a page or feature. Use whichever argument the schema offers for
  scoping replays to specific pages or features, and say in the report how the replays were scoped
- the frustration signal that is dominant for that entity (rage click, error click or dead
  click), if the schema lets you require a frustration signal in the replay, ideally on that same
  entity
- a minimum session length of 10 seconds, to filter out accidental sessions (check the unit the
  schema expects)

Keep 3 replays per hot spot. If the tool has no row limit argument, take the first 3 it returns.
If the tool caps how many replays it returns, the ones you get may all come from the last few hours
of the window rather than being spread across it. Check their start times and say in the report
which span the replays cover.

> **Note:** Don't claim to have watched the replay — surface session ID, duration, and a direct
> link so the PM can review it themselves.

### Step 5: Generate the Friction Report

The report's content is fixed by the structure below. How it is delivered depends on what the
assistant you are running in can do. Use the highest level available:

1. **Live dashboard.** If you can publish a page that reads Pendo data when it is opened (a hosted
   page or canvas with access to the connector), build the report as that page: the friction
   ranking as a sortable table or bar chart, the top finding highlighted, replays as links,
   feedback correlation as cards. Show the date the data was last read.
2. **Static visual.** If you can produce a rendered page or visual but it cannot fetch data itself,
   build the same layout from this run's numbers and label it as a snapshot with its date.
3. **Markdown.** Otherwise deliver the report as Markdown, in chat or as a file if the user asks
   for one — clearly organized text using headers, bullets and bold.

Tell the user which level you used. Never present a snapshot as live.

If another skill or a scheduled run invoked this skill and asked for a specific format (for example
plain text to fold into a digest), return that format and skip the levels above.

**Structure the report using the data from Steps 2–4:**

1. **Header** — app name and date range covered.
2. **Top finding** — the #1 ranked entity by friction score. State its score, name, the metrics
   that make it severe, and whether feedback corroborates it. Lead with the most concrete,
   specific fact available.
3. **Friction ranking** — a list or simple table of the top 6–8 entities from Step 2, sorted by
   friction score descending, with their rage/error/dead-click (and u-turn, for pages) counts.
4. **Feedback correlation** — state plainly whether recent bug-flagged feedback corroborates
   any of the ranked hot spots. If no matching feedback was found, say so explicitly — that's a
   data point in itself, not an omission.
5. **Hot spot deep dives** — a short write-up for each of the top 2–3 hot spots from Step 2:
   dominant signal (rage/error/dead-click), a one-sentence hypothesis, and its replay links
   from Step 4.
6. **Suggested next step** — one concrete, actionable recommendation based on the top finding.

### Step 6: Present the report

Share the report at the level chosen in Step 5. Keep it lean — the person should be able to
scan it in a few seconds and get to the #1 hot spot, whether feedback corroborates it, and the
suggested next step without digging. In chat, summarise the #1 hot spot, whether feedback
corroborates it, and the suggested next step.

---

## Tool hints

Names that matched each capability on the Pendo MCP server in **December 2026**. They may have changed
since. Find the tool by its description and read its schema, as described in "How this skill names
tools".

| Capability | Tool name on that date | Things the schema said then |
|---|---|---|
| List subscriptions and applications | `listAllApplications` | Takes no subscription argument |
| Find pages or features by name or meaning | `listPagesFeaturesAndEvents` | One type per call; a search term needs a search type with it |
| Rank pages or features by usage and frustration | `aggregateEntityUsage` | Dates go in one date-range object; sort values include rage, error and dead click counts, and u-turn count (pages only); 1 to 200 rows |
| Read distilled Listen feedback | `getFeedbackInsights` | Dates go inside a filters object; end date is exclusive; feedback type is a filter value |
| Cluster feedback into themes | `generateFeedbackTopics` | Same filters object; returns theme name, description and a count, not quotes |
| List session replays for a page or feature | `sessionReplayList` | Minimum duration in milliseconds; at most 31 days and 50 replays (the most recent ones); activity filter is a minimum only; no row limit argument; a page or feature is passed as an inline entity group, and an unknown ID is rejected |

---

## Error Handling

- **No entities returned for a sort key**: that signal may genuinely be at zero across the app —
  note it and move on, don't treat it as a tool failure.
- **A call is rejected for its arguments**: Re-read that tool's schema, rebuild the arguments from it, and retry once. If it fails again, report the error text and skip that section.
- **No matching bug feedback**: say so explicitly in the report rather than omitting the section;
  absence of feedback is itself a data point (either it's not being reported, or it's not visible yet).
- **No replays returned for a hot spot**: widen the date range or drop the minimum session length before concluding there's no evidence available.
- **Ambiguous app/product area name**: present candidate apps/pages from the search and
  confirm before running the full sweep.
