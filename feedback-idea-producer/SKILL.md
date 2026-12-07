---
name: feedback-idea-producer
description: 'Produces a digest of what customers are saying: pulls recent Pendo Listen feedback for your focus areas (or feedback you paste or export), filters out system-ingested noise, clusters it into typed themes (bug / feature request / pain point / praise), spots what is NEW since the last run, matches top themes to backlog ideas and proposes feedback links for your OK (automatic only if you turn that on), and suggests connecting each matched idea to its feature record. Renders a digest in chat, or a structured update for a digest composer. Single owner of linking Listen feedback to backlog ideas and of the feedback lens in the daily digest. Not for support-ticket trends (use support-trends-producer), call signal (use field-qual-producer), or composing the digest (use digest-composer). Triggers: "what are customers saying", "triage my feedback", "feedback themes", "what should I prioritise", "cluster my feedback", "link feedback to ideas", "daily/weekly feedback digest". Can also run on a schedule.'
license: MIT. LICENSE has complete terms
compatibility: >
  Standalone: works on pasted or exported feedback with no connectors. Optional: a Pendo data
  connector (such as the Pendo MCP server) that reads Listen feedback and ideas, with write access to
  link feedback to ideas (otherwise changes are listed for you to make by hand); a feature tracker;
  a chat channel for the digest. Feeds digest-composer if installed.
metadata:
  author: Pendo Product Operations
  version: "1.1.0"
---

## When to use

Use for a daily or weekly product review, feedback triage, or backlog grooming grounded in qualitative evidence. Triggers: "what are customers saying", "triage my feedback", "feedback themes", "what should I prioritise", "cluster my feedback", "link feedback to ideas", "daily/weekly feedback digest". Can also run on a schedule.

# Feedback & Idea Producer: the qualitative signal for the daily digest

A **producer**: it owns one source (Pendo Listen feedback, or feedback you provide) and produces a
short, structured, **delta-only** update each run. It works two ways:

- **On its own** (the default when nothing else is installed): it renders a readable feedback
  digest in chat (see "Standalone digest" below).
- **Alongside a digest composer** such as `digest-composer`, or an orchestrator that runs producers
  daily: it hands over the structured output in Step 6, and the composer places it under
  **💬 From the field & feedback** in the daily digest. Those skills are optional and live at
  https://github.com/pendo-io/Product-Loop. If they aren't installed, mention once that they exist
  and carry on.

It does **not** create ideas without approval. Its job: turn the window's raw feedback into
*"here's what customers are newly telling us, what type of thing it is, whether it's escalating,
and which backlog ideas it maps to"*, **linking** the new feedback to the matched idea (logged and
revertible), and **suggesting** the connection between that idea and its feature record.

"PM" below means whoever owns the product area. "Focus areas" are the product areas the user
cares about.

## How this skill names tools

This skill describes each Pendo data step as a **capability**: what you need and the inputs that
matter. It does not tell you which tool to call or what its arguments are named, because connectors
change their tool names and argument shapes over time.

For every capability:

1. Look through the tools your Pendo connector exposes and pick the one whose description matches
   the capability. If another connector offers a tool with a similar name, use the Pendo connector's.
2. Read that tool's current schema before the first call. Build the arguments from the schema: its
   argument names, its nesting, whether an end date is inclusive, which filters it accepts, and any
   cap on how many rows it returns. Check too for any default it applies when you leave an
   argument out; a default minimum can silently filter rows.
3. If the schema has no argument for something this skill asks for (a row limit, a filter), do it
   yourself on the returned rows and say so in the report.
4. If no connected tool provides a capability, skip that section, say which capability was missing,
   and carry on with the rest. Never invent a tool name or guess an argument.

The table under "Tool hints" lists the tool names that matched each capability on the date shown.
Treat it as a starting point for step 1, not as an instruction. If a hint and the live schema
disagree, the live schema wins.

**Writes.** Three capabilities in this skill change data in Pendo: linking feedback to an idea
(Step 5), creating an idea (Step 5), and, as a revert only, unlinking feedback from an idea (the
skill does not call it itself). Use the link and create capabilities only under the rules in Step 5:
a link needs the user's confirmation, or `feedback_idea.auto_link` set to `true`, and a create
always needs the user's approval. If no connected tool can do the write, or the user has not agreed
to writes, do not try another route: list the proposed changes for the user to make by hand (each
proposed link with the idea's title and ID and the feedback items' IDs; each proposed idea with its
draft), and say plainly that nothing was written to Pendo.

## Done

- **Result:** a readable feedback digest in chat (Step 7), or, under a composer, the structured
  object in Step 6.
- **Done when:** the digest has its header line; every surfaced theme carries a type, "N similar
  items · M accounts", and a real attributed quote; the Set aside, Coverage, and Idea backlog lines
  are present; every applied link is logged with its idea id and feedback ids; `last_run` is
  updated. A quiet run is the calm line with its direction instead of themes. Under a composer, the
  Step 6 object carries every key.
- **Next consumer:** `digest-composer` or the `daily-digest` conductor, which places it under
  💬 From the field & feedback. Run alone, the person who asked.
- **Intent:** discovery, not recap. When steps run out, name the gap rather than pad a theme.

## Boundaries and authority

Hard stops:

- Never create an idea on your own, because creating is the user's call (the autonomy boundary in
  Step 5); stage it as a 🟡 `create_idea` with the draft and create it only after approval.
- Never invent feedback, themes, quotes, or ids, because a quiet day is a valid answer and the
  composer merges on real ids; with nothing provided or connected, say so and stop, and with no ids
  emit an empty provenance set.
- Never take counts, quotes, or themes from the theme-clustering or insight capabilities, because
  they cannot be filtered by author and include system-ingested items; count from your own
  assignment of the kept raw feedback items.
- Never infer an account from an email domain or a name. Account names aren't unique; resolve by
  id, or keep the item's own account and say so.
- Never guess `idea_field` or create a tracker property; read the tracker schema, and if the field
  can't be resolved, skip the feature hop and name the gap.
- Never prompt on a scheduled run, because scheduled runs are non-interactive; use config, apply
  links only when `auto_link` is true, and stage everything else as 🟡.

**Authority.** Every write this skill can make:

- Pendo Listen: the link capability on 2 to 3 representative unlinked items per confident match,
  after one confirmation, or without asking when `auto_link` is true. Each applied link is logged so
  it can be reverted with the unlink capability; the skill does not call the revert itself. Read
  each link back (the item's `linkedIdeas` from the raw feedback read) before reporting it ✅.
- Pendo Listen: the create-idea capability, then the link capability on its representative items,
  only after the user approves. Re-read the new idea with the ideas read capability and its links as
  above before reporting it created.
- Feature tracker: sets `idea_field` on a record only after the user approves, then re-fetches
  the record to confirm the value.
- A chat channel: posts the digest only when `feedback_idea.standalone_digest` is set, and confirms
  it by opening the link to the posted message that the tool returns.
- Its own `config.json`: `last_run` every run, the `idea_index` cache at setup or refresh, and
  focus areas or other values when the user agrees to save them. Re-read the file after each write.

A write that doesn't read back is reported as unconfirmed, not done. Everything else is read-only.

## Judgment vs mechanics

The model judges: clustering kept items into themes, each theme's type, urgency in the escalation
scan, whether an idea match is confident, quote choice, and phrasing. Connector tools gather the
feedback, ideas, existing links, and account metadata. These mechanics are still done by the model
from prose and are candidates for code: sub-window merging and the per-day coverage tally, item and
distinct-account counts, distinct-source counting, the NEW-since-last-run mark, backlog slice
merging and the full-read count check, and the ARR sum and concentration share.

## Honesty

- An empty result is valid: emit the calm line with its direction (Step 6), never a padded theme.
- Couldn't check is not nothing there: a capped pull gets a coverage note, a partial backlog gets
  "couldn't check the full idea backlog (read N of M)", an unset tracker or `idea_field` is skipped
  and named, and no source at all means say so and stop.
- Label proxies and partial samples: "ARR resolved for N of M accounts" with any concentration
  flag, machine-written and imported items labeled wherever they appear.
- No time estimates.

**Before presenting**, check: no capped pull without its coverage line; no `-42` item counted when
its owning producer ran; no theme without a quote; no stub `idea_link`; no `one_line` that restates
its quote. Fix what fails and check once more; if a check still fails, ship with the failure named.

## Sources, in order of preference

1. **Pendo connector connected** (Pendo Listen): the full workflow below, including idea matching,
   linking, and ARR.
2. **No Pendo connector:** ask the user to paste feedback or share an export (CSV or similar; ideally
   with item id, date, author, account, text, and product area). Run Steps 1 to 4 and the
   rendering rules on that data. Idea matching (Step 5) runs only against an idea list the user
   also provides, and only as suggestions: nothing is linked. A theme with no match in that list
   and enough distinct sources still gets a new-idea draft, handed over as text; with no idea list
   there is nothing to check a match against, so skip drafts and say so. ARR (Step 5c) runs only if
   the export carries account ARR. Say which steps were skipped and why.
3. Nothing provided and nothing connected: say so plainly and stop. Never invent feedback.

## Config it reads (never hardcode identity)

All identity comes from config. When a composer or orchestrator is present it may supply these;
when run alone, keep them in a local `config.json` (shape in `config.example.json` in this folder)
or ask for them once and offer to save:

- `focus_areas`: the user's product area(s); resolve to Pendo **product-area IDs** (capability:
  *list the product areas in a subscription*; under the conductor, use its `pendo.product_area_ids`
  when set). If none set, fall back to the full firehose and say so.
- `feedback_idea.subscription_id`: the Pendo subscription that holds your Listen data (from the
  Pendo connection). When the daily-digest conductor runs this skill (or its shared config exists at
  `<workspace>/.daily-digest/config.json`),
  read the conductor's `pendo.subscription_id` first, then this key.
- `feedback_idea.window_days`: how many days back to look. Default 7; when the window holds fewer
  than about 15 items, widen it to 14 on your own.
- `feedback_idea.auto_link`: whether confident feedback-to-idea links are applied without asking
  (default `false`; see Step 5).
- `feedback_idea.standalone_digest`: optional `{channel, cadence}` if the user also wants the
  categorized digest posted somewhere (for example a team chat channel). Default off; the digest
  renders in chat.
- `feedback_idea.feature_tracker`: optional. The team's feature tracker (a database, ticket
  project, or similar) to reconcile ideas against, as `{type, ref}`. If unset, skip the
  idea-to-feature hop and say so.
- `feedback_idea.idea_field`: the feature-record property that stores the linked **idea** (for
  example a Pendo Listen idea). Used to detect whether an idea is already connected to a feature and, if not, to suggest
  the connection. Read the tracker's schema to confirm it exists. Never create it. If it can't be
  resolved, skip the tracker hop and say so (don't guess a property).
- `feedback_idea.arr_field`: the account-metadata field that holds ARR in your Pendo
  subscription (for example `account.<your_crm_group>.<arr_field>`). No default: ask at setup.
  Used only for the fallback ARR computation (Step 5c).
- `feedback_idea.crm_account_id_field`: optional. The account-metadata field that holds the
  account's CRM (for example Salesforce) id, used to emit the `account:crm:` provenance key.
- `feedback_idea.new_idea_min_sources`: how many distinct sources an unmatched theme needs before
  the producer drafts a new idea for it (default `3`; see Step 5).
- `feedback_idea.arr_concentration_threshold`: flag single-account ARR concentration at/above
  this share (default `0.5`).
- `feedback_idea.idea_url_pattern`: URL template for hyperlinking an idea by id (for
  example `<your Pendo app URL>/s/{subscriptionId}/listen/validate?openItem={ideaId}`); render
  the idea **title** as the link text. Read `org_constants.feedback_idea_url_pattern` first when
  the daily-digest conductor passes it (or its shared config exists at
  `<workspace>/.daily-digest/config.json`), then this key. If neither is
  set, reference the idea by title without a link, plus its id in plain text when the id is known.
- `feedback_idea.idea_index`: the cached map of existing backlog ideas in the user's areas (idea id
  to title and area), built in Setup step 2 and refreshed weekly or on demand, so each run matches
  themes against a known set. With a pasted idea list, build it from the paste. Starts empty.
- `last_run`: timestamp of the previous run, for the NEW-since-last-run delta. If absent, treat
  everything in the window as new and say so.

Every run reads `last_run` and `idea_index` from config, never from the conversation.

On an interactive run the user may name a product area or window inline. On a **scheduled run
never prompt**: use config, apply links only if `auto_link` is true, and stage everything else.

## Setup (first run, then refresh occasionally)

Ground the skill in the person's world before the recurring loop runs.

1. **Confirm focus areas: the FULL scope, not a subset.** Read `focus_areas`; if empty, ask once and save. **If the user leads multiple areas** (has PMs reporting to them), resolve their *entire* portfolio (every product area they own) and treat all of them as in-scope. Do **not** quietly narrow to a convenient subset: pull each area in the sweep and account for **all** of them in the output, including the quiet ones (render a swept-but-empty area explicitly, for example *"Calendar Sync: quiet"*), so a leader can trust the read is complete. If you cannot resolve an area to a Pendo product-area ID, say so rather than dropping it silently. (With pasted data, match areas to the product-area labels in the data instead.)
2. **Figure out the relevant existing ideas.** For those areas, pull every current backlog idea
   (the ideas read capability scoped to the areas, read in full as in Step 5) and build a lightweight map of what already exists, so each
   run matches against a known set rather than searching cold. Cache it in
   `feedback_idea.idea_index` (refreshed weekly or on demand).
3. **Reconcile ideas and feature records** (only if a feature tracker is configured). For each of
   those existing ideas, check the `idea_field` on records in `feedback_idea.feature_tracker`.
   Present the connections that are **missing** as a batched 🟡 (*"these {N} ideas in your areas
   aren't linked to a feature record yet. Connect them?"*) so the person establishes the mapping
   once. After setup, each run only has to handle the *new* ideas that surface.

This is a setup/refresh activity, not part of every run; the workflow below assumes the index
exists (and rebuilds it if missing).

## Workflow

### 1. Pull raw feedback (delta-aware)
Capability: *list the subscriptions and applications this connection can read.* Confirm the
subscription. Then capability: *read raw feedback items from Pendo Listen over a date range.* Inputs
that matter: the subscription, the product areas resolved from `focus_areas`, the window start, and
the window end. Check whether the end date is inclusive; if it is exclusive, set the end to
tomorrow, since an end of today would drop today's items.
Mark each item **NEW** if its submission date is after `last_run` (the discovery delta); older
items are context, not surfaced unless part of an escalating trend. (With pasted data, use the
item dates the same way.)

**Result cap.** The feedback read returns a capped number of items per call (about 30 on the date
in the hints) and has no paging. If a call comes back at or close to its cap, or reports more
matches than it returned (for example "most recent 30 of N"), assume it was truncated: split the
window into smaller date ranges (or one call per product area) and merge by item `id`. When the end
date is exclusive, make each sub-window's end the next sub-window's start (for example `<date A>` to
`<date B>`, then `<date B>` to `<date C>`), so no day falls between two ranges. **Coverage check:**
tally the merged items per
submission day and confirm the per-day counts across all sub-windows add up to the merged total
and, when the tool reports one, to its total for the full window; a day with no items inside a busy
window, or a merged total below the reported total, means a gap, so re-pull that day. Always record
a **coverage note**: how many items were retrieved against the reported total, over which ranges,
and whether any range still hit the cap (for example *"Coverage: N of N over 2 date ranges; no
range hit the cap"*, or *"Coverage: N items over 2 date ranges; 1 range returned 30, so it may be
incomplete"*). Render it in the standalone digest and append it as a final sentence of `insight` in
the structured output. Never present a capped pull as the complete window.

### 2. De-duplicate against the support and field producers
Drop system-ingested items (`createdBy.id == "-42"`) that the support and field producers already own, depending on whether they run. Read [references/dedup.md](references/dedup.md) for the rules.

### 3. Cluster into themes and type them
Cluster the **kept** items from Step 2 yourself, reading each item's text. The capability *cluster
feedback into themes* (same filters) is an optional hint: it returns only a theme name, a
description, and a count of related insights (no quotes, sentiment, or item ids), and its counts
include system-ingested items.
Use its names and descriptions as candidate theme labels if they fit, then assign each kept item to
a theme yourself. Take every quote from the raw item text (the raw feedback read), attributed per Step 2,
and derive each theme's sentiment from its items. Counts come from your own assignment, never from
the tool's count. (With pasted data, cluster the items the same way.) For each
theme, also assign **one type** (**Bug / Feature Request / Pain Point / Praise / Other**) from its
title and quotes. **Compute two evidence counts per theme, the number of feedback ITEMS and the
number of DISTINCT ACCOUNTS, and carry them through (rendered "N similar items · M accounts").**
Sort by volume, weighting recency (a theme that's mostly NEW this window ranks above an older steady
one). The capability *summarise feedback into insights* can inform the one-line cross-cutting summary, but it also draws on
system-ingested items: ignore any insight that rests only on items set aside in Step 2, and never
quote from it.

### 4. Escalation scan (before prioritising by volume)
Flag any theme that signals urgency, for example an outage, a compliance/security concern, a
churn/enterprise blocker, or the same account recurring across distinct sources. These are examples,
not a closed list: judge urgency from the items themselves. One enterprise blocker outweighs
twenty feature requests; escalations lead the output regardless of volume.

**Same account recurring counts distinct sources, not items.** For each account in a theme, count
the distinct sources its items came from: separate calls, meetings, tickets, survey responses,
in-app submissions, or other conversations. Items that share a source id, source link, or source
record, or that were logged from the same call or meeting, count **once**, so one call logged as
several items is one source. When an item carries no source reference, treat items for the same
account by the same author on the same day as one source; otherwise count each such item as its own
source. The recurrence escalation needs the account to recur across two or more distinct sources.
This changes only the escalation check; `item_count` and `account_count` are counted as before.

### 5. Match top themes to ideas, and LINK
Check existing links first, match top themes to ideas and link them, suggest the feature record (5b), and attach ARR (5c). Read [references/idea-matching.md](references/idea-matching.md) for the full procedure.

### 6. Emit the structured producer output
When a composer or orchestrator is present, or the user asks for it, hand over this compact object
(when run alone, render the standalone digest below and include this block only on request):

```
category: field_and_feedback           # -> 💬 From the field & feedback
headline_theme: { name, type, item_count, account_count, sentiment, delta, one_line (full sentence), quote, escalation: bool, source_link, provenance }
themes: [ up to ~5, each { name, type, item_count, account_count, sentiment, new_since_last_run, maps_to_idea: {id, title, idea_link, arr: {total, resolved_accounts, total_accounts, top_account:{name,share}, source:"native"|"computed"}|null}|null, feature_record: {id,title}|null, quote (real, attributed), patterns: [ { desc, quote, accounts, count } ], link, provenance } ]
insight: "<one-line cross-cutting summary>"
handled: [ { kind: linked_feedback_to_idea | created_idea, idea, idea_link, feedback_ids, theme, arr } ]                        # -> ✅ links done this run
staged_actions: [ { kind: connect_idea_to_feature | create_idea | create_feature | pick_idea, idea?, feature?, feedback_ids?, theme, deep_link, draft? } ]  # -> 🟡
                # draft (create_idea for a theme with new_idea_min_sources+ distinct sources): { title, problem, who_affected: { account_count, arr|null }, quotes: [ { text, attribution, link } ], suggested_area, source_count }
escalations: [ { theme, why, accounts, link } ]                                                             # -> 🔴 if truly blocking (a judgment; Step 4's list gives examples, not a closed list)
set_aside_count: <# items set aside because another producer covers them (Step 2), or as noise>
```

When nothing could be written to Pendo (see "Writes"), `handled` stays empty for those links, the
proposed links and ideas go in `staged_actions` with their ids, and a final sentence of `insight`
says nothing was written to Pendo.

**Contract keys are stable and tool-neutral.** The field names above and the provenance key
prefixes below are the interface a composer reads, so keep them exactly as written whatever the
underlying tool: `feature_record` holds the matched feature record from whatever tracker you use,
`feedback_item:` / `idea:` hold the feedback and idea ids from whatever feedback tool supplied them
(for example Pendo Listen), and `account:analytics:` holds the account id from that tool.

**`provenance` (per theme/headline) is the composer's de-dup key**, the set of stable ids behind the
theme: `idea:<id>` (from `maps_to_idea.id`), each contributing `feedback_item:<id>` (the
ids the Pendo connector returns for feedback items and ideas, up to the top few), and for each account **both**
`account:analytics:<id>` and, when `crm_account_id_field` is set and the account carries a value,
`account:crm:<crm account id>`. This is what lets a feedback theme correlate with other producers'
CRM-keyed accounts. The composer merges any item sharing a non-account key with another producer's
item (a ticket that became feedback, a call that became an idea), so always emit the real ids, never
fabricate them. With pasted data, a matched pasted idea that carries an id becomes an `idea:<id>`
key (and pasted feedback items with ids become `feedback_item:<id>` keys); an idea or item with no
id gets no key. With no ids at all, emit an empty provenance set rather than invented ids.

Keep it **discovery, not recap**: only what's new or escalating; exclude anything that came straight
to the user. If nothing is new, emit a single calm line that still carries **direction**: the
new-item count plus the delta vs the prior window (for example *"quiet in your areas: 3 new items this week,
about the same as last week; nothing to action"*). Never pad and never invent a theme; a quiet day is
a valid, useful answer.

**Rendering contract (for the composer and for the standalone digest):** write `one_line`, `quote`, and theme text as **complete sentences** (no truncation), and **always carry a real, attributed customer quote for the headline theme and every surfaced pattern. Quotes are the highest-value signal; never drop them in favor of bare account lists.** **Prefer genuine customer voice, but never drop, placeholder, or de-weight a quote for lack of it.** An employee-authored item counts toward evidence like any other. When it was submitted *on behalf of* a customer, attribute the quote to that customer, not the employee. When an employee is summarizing a customer's situation, an internal doc, or a contractual ask, and that summary is the best representation of the signal, **use the employee's own words**, attributed to them and what they're summarizing (for example *"Sam Okafor, account manager, relaying what Initech's operations team asked for on a renewal call"*). Only prefer a plain customer quote when one is genuinely stronger. **Do not disqualify or discount a quote because its underlying source is old**: staleness of a linked doc, ticket, or call is not a reason to drop or down-rank the signal. Never render a "no quote" placeholder and never fabricate one: always surface the single best available quote, customer or employee. **The `one_line` and the `quote` must complement, never restate each other**: the one_line carries the analytical framing (severity, scope, why it matters); the quote adds the primary-source voice and specifics the framing omits. If the best quote would just repeat the summary, compress the summary to a short setup and let the quote carry the substance. Never print two sentences that say the same thing. Each theme's **patterns render as bullets**, and pattern bullets are **customer-signal only** (what's happening + a real attributed quote + accounts + `N similar items`). The idea match, the link (✅), and the ARR render as a **separate status line beneath the theme headline, never as a pattern bullet**, so at a glance the bullets are unmistakably the customer signal. Every idea reference carries a **complete** `idea_link` (the full `feedback_idea.idea_url_pattern` with `{subscriptionId}` and `{ideaId}` both substituted, never a bare section URL like `…/listen`) so it renders as a **hyperlink**; if the pattern is unset or an id is missing, cite the idea by title, plus its id in plain text when known, rather than emitting a section-level stub. Every theme shows its **evidence count** ("N similar items · M accounts") and, where resolved, the idea's **ARR** with any concentration flag.

### 7. Standalone digest (when run on its own)
When no composer is present, render the output from Step 6 as a readable markdown digest in chat,
following the rendering contract above:

```
Feedback digest: <focus areas> · <date> · <window>
<one calm line on a quiet day, or a one-sentence headline naming the headline theme / escalation>

💬 From the field & feedback
**<Theme name>** (<type> · N similar items [(K machine-written)] · M accounts · <sentiment>)
 • <pattern: what's happening, "real quote" (attribution), accounts>
 Status: matches [<idea title>](<idea_link>) · linked 3 items · ~$ARR (N of M accounts resolved)
<one entry per surfaced theme; swept-but-quiet areas listed as "<area>: quiet">

Insight: <one-line cross-cutting summary>

✅ Handled for you: <links applied this run, each hyperlinked>
🟡 Needs your OK: <staged actions: create idea (with the draft for a well-evidenced theme), pick idea, connect idea to feature>
🔴 Needs you to act: <truly blocking escalations only>

Set aside N items (<reasons>).
Coverage: <items retrieved, date ranges, and whether any range hit the ~30-item cap>
Idea backlog: <read N of M per area; "couldn't check the full idea backlog (read N of M)" when partial>
```

Omit ✅ / 🟡 / 🔴 lines that are empty. One complete sentence per item. When nothing could be
written to Pendo, the 🟡 line lists each proposed link (idea title and ID, feedback IDs) and each
proposed idea for you to make by hand, and the digest says nothing was written to Pendo. If
`feedback_idea.standalone_digest` is set, also post this digest to the configured channel on its
own cadence, in addition to showing it in chat. When a composer is present, this digest is not
rendered; the composer narrates the structured output instead.

## Scheduling (optional)

The skill runs on demand. To run it automatically, register it with whatever scheduler your
assistant provides (for example a daily or weekly scheduled task) with the prompt "Run
feedback-idea-producer for my focus areas". Daily is the default cadence; weekly (for example
Monday) also works. Scheduled runs are non-interactive: no mid-run prompts; links apply only when
`auto_link` is true, and every other decision is staged as a 🟡 for the next time the user opens
the chat. Update `last_run` at the end of every run.

## Degrade gracefully

- Pendo connector not connected: use pasted or exported feedback (see Sources); if none, say so and stop.
  New-idea drafts are still written and handed over as text; nothing is created.
- No connected tool can link feedback to ideas or create ideas, or the user has not agreed to
  writes: list the proposed links and drafts for the user to make by hand, and say nothing was
  written to Pendo; every read step still runs.
- The link or create step fails: surface the ids for manual linking, and say nothing was written.
- A call is rejected for its arguments: re-read that tool's schema, rebuild the arguments from it,
  and retry once. If it fails again, report the error text and skip that section.
- The feedback read hits its cap even after splitting the window, or the coverage check
  finds a gap it can't close: report what was retrieved against the reported total and say the
  coverage is partial.
- The area's full idea backlog can't be read (filter slices don't add up to the total, an error, or a cap): propose
  existing-idea matches from the partial list, produce no new-idea draft, and say "couldn't check
  the full idea backlog (read N of M)".
- Feature tracker or `idea_field` can't be resolved: skip the feature hop and name the gap
  rather than guessing.
- Running under a composer and nothing is available: emit nothing and let the composer name the gap.

## Tool hints

Names that matched each capability on the Pendo MCP server in **December 2026**. They may have changed
since. Find the tool by its description and read its schema, as described in "How this skill names
tools".

| Capability | Tool name on that date | Things the schema said then |
|---|---|---|
| List subscriptions and applications | `listAllApplications` | Takes no subscription argument; returns every subscription with its apps |
| List product areas | `listProductAreas` | Subscription required; optional fuzzy name search; returns id, name and description |
| Read raw Listen feedback | `getFeedbackItems` | Subscription required; dates, product areas and visitors go inside a filters object; end date is exclusive; at most 30 items; no paging or row-limit argument; each item may carry `linkedIdeas` (idea IDs; if absent, ideas list their linked feedback items), `onBehalfOf`, `createdBy`, `account` and `source` |
| Cluster feedback into themes | `generateFeedbackTopics` | Same filters object, but no assignee or label filter; returns theme name, description and a count of related insights. The exact names of those returned fields were not checked on that date |
| Summarise feedback into insights | `getFeedbackInsights` | Same filters object, but no assignee or label filter; returns a summary, explanation and supporting quote |
| Read backlog ideas | `getIdeas` | Subscription required; filters object takes product areas, a status-name filter, a date range, meaning-based and exact-match search terms, and idea IDs; at most 30 ideas; no paging or limit argument; each idea carries `linkedFeedbackItems` and its votes. Whether the tool reports a list of available statuses was not checked on that date |
| Link a feedback item to an idea (write) | `linkIdeaAndFeedback` | Needs the subscription, the idea ID and one feedback item ID per call |
| Unlink a feedback item from an idea (write, revert only) | `unlinkIdeaFeedback` | Same inputs as the link tool |
| Create a backlog idea (write) | `createIdeaItem` | Needs the subscription, at least one application ID, a title (up to 200 characters) and a description (up to 10000); optional product area IDs; its description asks you to read every non-empty field back to the user before submitting; returns the new idea's ID and URL |
| Look up accounts and read an account-metadata field | `listAccounts` | Subscription required; a field list picks the metadata to return; works either from a segment (default) or by search, which is fuzzy on name or ID; the schema has no exact-ID lookup, so check each returned account's ID against the one you want |

Other capabilities in this skill use tools outside the Pendo connector: reading and writing the
feature tracker uses whichever tracker is connected, and posting the digest uses whichever chat
channel is connected.

## Connectors (all optional)
- **Pendo connector**: the capabilities in the Tool hints above. The link, create and unlink
  capabilities are writes; the rest are reads.
- **Feature tracker** (the team's own): read records and the `idea_field`, and write the connection
  only on approval.
- **Chat channel**: only if `standalone_digest` posting is enabled.

## Principles
- **Producer first**: emit structured signal; a composer narrates it when present, and the skill
  renders its own digest when it isn't.
- **Delta + discovery**: what's new since last run, escalations first, no recap, no already-seen.
- **Link feedback to ideas** (logged and revertible, automatic only when enabled); the
  idea-to-feature connection is *suggested*, never silent.
- **Weigh by revenue, not just volume**: attach each idea's associated ARR (native when available,
  else an exact-id account join) and flag single-account concentration.
- **Every idea reference is a hyperlink**: carry `idea_link` so the reader jumps straight to it.
- **Config-driven, not hardcoded**: focus areas, subscription, cadence, channel, feature tracker,
  the Listen-idea field, ARR field, and idea-URL pattern all come from the user's setup.
