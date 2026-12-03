---
name: pulse
description: A quick read on how a product area is doing right now, with visitors, accounts, feedback, and frustration signals in one view and no dashboard required. Compares the last 7 days with the prior 7, clusters recent feedback into themes, surfaces rage clicks, errors, and u-turns, and ends with one thing to watch. Use Monday morning before planning or standup, for a quick check before a leadership conversation, or after a quiet period when you want to know what moved. Trigger on "/pulse" or "/pulse <product area>".
license: MIT. LICENSE has complete terms
compatibility: >
  Needs a connected Pendo data connector (such as the Pendo MCP server) that can read usage for pages
  and features, read Listen feedback, and read frustration signals (frustration counts or session replays).
  Works in any assistant that can call that connector.
metadata:
  author: Pendo Product Operations
  version: "1.1.0"
---

# pulse

A quick read on how a product area is doing right now. Visitors, accounts, feedback, and frustration signals — all in one view, no dashboard required.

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
   yourself on the returned rows and say so in the digest.
4. If no connected tool provides a capability, skip that section, say which capability was missing,
   and carry on with the rest. Never invent a tool name or guess an argument.

The table under "Tool hints" lists the tool names that matched each capability on the date shown.
Treat it as a starting point for step 1, not as an instruction. If a hint and the live schema
disagree, the live schema wins.

## When to use

- Monday morning before planning or standup
- Quick check before a leadership conversation
- After a quiet period when you want to know what moved

## Usage

```
/pulse
/pulse <product area>
```

If no product area is given, ask the user which area to focus on before proceeding.

---

## Workflow

### Step 1: Get app context

Capability: *list the subscriptions and applications this connection can read.* Confirm the
subscription and the application to use. If more than one fits, ask.

### Step 2: Find the relevant pages and features

Capability: *find tagged pages and features by name or meaning.* Run it once for pages and once for
features, searching for the product area, and keep up to 10 candidates of each type.

Keep the top 5 pages and top 5 features by relevance. If the tool cannot rank by relevance, judge
relevance yourself from the names and descriptions returned.

### Step 3: Visitors and accounts — last 7 days vs prior 7 days

Capability: *measure usage of one page or feature over a date range.* Inputs that matter: the
subscription, the page or feature (its type and ID), and the date range. You need back: visitors,
accounts, and total events.

For each of the top pages and features, measure it twice — once for the current period and once for
the prior period:

```
period 1: today minus 7 days → today
period 2: today minus 14 days → today minus 7 days
```

Build both date ranges from the schema's rules (whether the end date is inclusive, whether a
relative range counts today) so that the two periods are the same length and do not overlap. If the
tool can only express "the last N days" and not an earlier week, use explicit start and end dates
for the prior period. If a tool offers to compare a period with the one before it in a single call,
you may use it, but check that its summary rows give you visitors and accounts per page or feature
and do not add up rows to get totals.

Calculate the delta (absolute and percentage) for visitors and accounts between the two periods.

Flag anything that moved more than 10% in either direction.

### Step 4: Recent feedback

Capability: *read raw feedback items from Pendo Listen over a date range.* Inputs that matter: the
Listen subscription and the last 7 days. Ask for up to 20 items; if the tool returns fewer per call
and offers no way to get more, use what it returns and state the count. Check whether the end date is
inclusive when you build the range.

Before counting, set aside items that carry no feedback of their own: integrations create some
items automatically (for example from call recordings) whose text is only a meeting title, a
greeting, or empty. Say how many you set aside, and apply the counts below to what remains.

If there are 5 or more items, use the capability *cluster feedback into themes* with the same
filters to group them. Surface the top 3 themes with a count of how many items fall into each. If the
tool returns each theme's count of insights rather than of feedback items, say which you are
reporting, or count the items yourself from the ones you pulled.

If fewer than 5 items, list them individually with a one-line summary of each.

### Step 5: Frustration signals

Capability: *read frustration signals (rage clicks, errors, u-turns) for the area's pages and
features over the last 7 days.* Take them from whichever tool the connector offers for this. The
usage tool from Step 3 may already return rage-click, error-click and u-turn counts for each page
or feature; if so, use those and make no extra call. A tool that lists tracked issues only counts
if its description says it covers page and feature frustration; one that tracks issues in AI-agent
conversations does not.

Surface any issues that appear more than twice. For each, note the page or feature it's on and the
number of affected visitors. If the tool gives event counts but not affected visitors, report the
counts and say so.

If no frustration signals come back, or no connected tool gives them, use the capability *list session replays
for a date range, filtered by frustration type.* Filter to rage clicks and errors, using the exact
frustration names and the date arguments its schema gives (replay tools often take plain start and
end dates, and a minimum session length in milliseconds). Surface the top 3 sessions by severity. If
the tool does not rank by severity, rank the returned sessions yourself by how many frustration
events each has, and say so. If the tool caps how many replays it returns, they may all come from
the last few hours of the period; check their start times and say which span they cover.

---

## Output format

Keep it tight. The whole digest should be readable in under 2 minutes.

```
## Pulse — [Product Area] — [Date]

### Usage (last 7 days vs prior 7 days)
- Visitors: X (▲/▼ Y%)
- Accounts: X (▲/▼ Y%)
- Notable movements: [any page/feature that moved >10%]

### Feedback themes
1. [Theme] — X mentions
2. [Theme] — X mentions
3. [Theme] — X mentions

### Frustration signals
- [Issue type] on [page/feature] — X visitors affected
- [Issue type] on [page/feature] — X visitors affected

### One thing to watch
[One sentence — the most important signal from this pulse that warrants a closer look]
```

End with a one-sentence "one thing to watch" — the signal most likely to need action this week.

### Delivering the digest

The digest's content is fixed by the format above. How it is delivered depends on what the assistant
you are running in can do. Use the highest level available:

1. **Live dashboard.** If you can publish a page that reads Pendo data when it is opened (a hosted
   page or canvas with access to the connector), build the digest as that page: usage as a
   this-week-versus-last-week comparison, feedback themes as cards, frustration signals as a list.
   Show the date the data was last read.
2. **Static visual.** If you can produce a rendered page or visual but it cannot fetch data itself,
   build the same layout from this run's numbers and label it as a snapshot with its date.
3. **Markdown.** Otherwise deliver the digest as Markdown, in chat or as a file if the user asks for
   one.

Tell the user which level you used. Never present a snapshot as live.

If another skill or a scheduled run invoked this skill and asked for a specific format (for example
plain text to fold into a digest), return that format and skip the levels above.

---

## Tool hints

Names that matched each capability on the Pendo MCP server in **December 2026**. They may have changed
since. Find the tool by its description and read its schema, as described in "How this skill names
tools".

| Capability | Tool name on that date | Things the schema said then |
|---|---|---|
| List subscriptions and applications | `listAllApplications` | Takes no subscription argument |
| Find pages or features by name or meaning | `listPagesFeaturesAndEvents` | One type per call; a search term needs a search type with it; has a row limit |
| Measure usage of one page or feature | `entityUsage` | One entity per call, needs its type and ID and a date-range object; the summary gives visitors, accounts and events; a relative range cannot express the prior week, so use absolute dates. `aggregateEntityUsage` can compare a period with an earlier one in one call; do not add up its rows for totals |
| Read raw Listen feedback | `getFeedbackItems` | Dates go inside a filters object; end date is exclusive; at most 30 items; no separate limit argument |
| Cluster feedback into themes | `generateFeedbackTopics` | Same filters object; returns theme name, description and a count of insights, not quotes |
| Read frustration signals | `entityUsage` | Its summary also gave rage-click, error-click, dead-click and u-turn counts, as events, not visitors. `listTrackedIssues` covered AI-agent conversations only |
| List session replays by frustration | `sessionReplayList` | Dates are plain start and end dates, both inclusive; minimum duration in milliseconds; frustration names are camelCase (`rageClick`, `errorClick`); at most 31 days and 50 replays (the most recent ones) |

---

## Error Handling

- **A call is rejected for its arguments**: Re-read that tool's schema, rebuild the arguments from it, and retry once. If it fails again, report the error text and skip that section.
