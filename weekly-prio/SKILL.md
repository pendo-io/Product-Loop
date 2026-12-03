---
name: "weekly-prio"
description: "Pull, cluster, and prioritise recent product feedback from Pendo Listen, then link the top themes directly to existing ideas in your product backlog. Use this skill for weekly or daily product prioritisation rituals, feedback triage, backlog grooming informed by qual data, or any time you want to know \"what are customers telling us right now?\" Trigger on phrases like \"weekly prioritisation\", \"triage my feedback\", \"what's customers are saying this week\", \"pull recent feedback\", \"link feedback to ideas\", \"what should I prioritise\", \"feedback themes\", \"cluster my feedback\", \"what are the top themes\", \"morning product review\", \"daily feedback digest\", or any request to review, sort, or act on recent customer feedback. Also trigger when someone asks what to work on next or wants to ground their backlog in customer evidence."
license: MIT. LICENSE has complete terms
compatibility: >
  Needs a connected Pendo data connector (such as the Pendo MCP server) that can read Listen
  feedback and backlog ideas. Linking feedback to ideas needs a connector tool that can write; without
  one the skill lists the proposed links for you to make by hand. Competitive research needs web
  search; the conviction document needs a connected document workspace or a pasted document. Works in
  any assistant that can call those tools.
---

# Weekly Prio

Pull recent customer feedback from Pendo Listen, cluster it into actionable themes, score themes
by volume and recency, link the top items to ideas in your product backlog, and run a targeted
competitive intel sweep framed by your product conviction document. Run this every Monday morning
(or whenever you need to ground your priorities in real customer evidence).

## How this skill names tools

This skill describes each data step as a **capability**: what you need and the inputs that matter.
It does not tell you which tool to call or what its arguments are named, because connectors change
their tool names and argument shapes over time.

For every capability:

1. Look through the tools your Pendo connector exposes and pick the one whose description matches
   the capability. If another connector offers a tool with a similar name, use the Pendo connector's.
2. Read that tool's current schema before the first call. Build the arguments from the schema: its
   argument names, its nesting, its units, whether an end date is inclusive, which filters it
   accepts, and any cap on how many rows it returns. Check too for any default it applies when you leave an
   argument out; a default minimum can silently filter rows.
3. If the schema has no argument for something this skill asks for (a row limit, a filter), do it
   yourself on the returned rows and say so in the report.
4. If no connected tool provides a capability, skip that section, say which capability was missing,
   and carry on with the rest. Never invent a tool name or guess an argument.

The table under "Tool hints" lists the tool names that matched each capability on the date shown.
Treat it as a starting point for step 1, not as an instruction. If a hint and the live schema
disagree, the live schema wins.

**Writes.** Two capabilities in this skill change data in Pendo: linking feedback to an idea
(Step 6) and creating an idea (Step 5). Use them only after the user has agreed to the specific
change. If no connected tool can do the write, or the user has not agreed to writes, do not try
another route: list the proposed changes for the user to make by hand, and say plainly that nothing
was written to Pendo.

## Workflow

### Step 1: Gather Context

**Ask the user (if not already known):**
- Product area / label to focus on (e.g., "Reporting", "Calendar Sync", "Onboarding") — or "all"
- Time window (default: last 7 days; suggest 14 days if volume is likely low)

**First run only: ask for your direct competitors.** Read `config.json` in the working folder
first. If `weekly_prio.competitors` is missing, ask once: "Which direct competitors should the
weekly competitive sweep cover? Name two to five, or say none." Save the confirmed names to
`weekly_prio.competitors` (a list of names; an empty list means none) and leave other sections
of the file untouched. Later runs read the saved list and don't ask again unless the user says
"change my competitors". On a scheduled or unattended run, never ask: use what is saved. If you
cannot read or write that file in this assistant, ask for the names at the start of each
interactive run and use them for that run only.

**Get subscription context.** Capability: *list the subscriptions and applications this connection
can read.* Confirm the subscription that holds the Listen feedback. If more than one fits, ask.

If the user named a product area and the connector can list product areas, resolve the name to an
area there. If several areas match, show them and ask which to use rather than picking one.

---

### Step 2: Pull Raw Feedback

Capability: *read raw feedback items from Pendo Listen over a date range.* Inputs that matter: the
Listen subscription, the start and end of the window, and the product area or label if one was
specified. Check whether the end date is inclusive; if it is exclusive, set it to the day after
the last day you want. Aim for up to 100 items. If the tool returns fewer per call and offers no
way to get more, you may split the window into consecutive shorter date ranges and join the
results, or use what it returns; either way, state the count and the span the items cover.

Check which filters this tool and the clustering and insight tools in Steps 3 and 4 each accept.
A label filter may be accepted on one and not on another. Where a filter is not accepted, use the
nearest scoping the schema offers (such as a product-area or keyword filter) and say so in the
report.

**Set aside items with no feedback in them.** Integrations create some items automatically (for
example from call recordings), and some of those carry no feedback of their own: the text is only a
meeting title, a greeting, or empty. Set these aside before clustering and count them. Keep an
imported item that does carry real feedback, and label it as imported. The clustering and insight
tools in Steps 3 and 4 cannot leave these items out, so check their themes, counts and quotes
against the items you kept before using them.

**Report to user:** "Pulled [N] feedback items from the last [X] days; set aside [M] with no
feedback in them."

If fewer than 10 items remain, suggest widening to 14 or 30 days before continuing.

---

### Step 3: Cluster Into Themes

Capability: *cluster feedback into themes*, using the same filters as above where the tool accepts
them. You need back: theme names and how many items each covers. If the tool returns themes
without representative quotes or sentiment, take each theme's quotes and judge its dominant
sentiment from the raw items you already pulled.

**Post-process:**
- Sort by volume (most-mentioned first)
- Annotate each theme with item count, dominant sentiment, and product area mapping

**Confirm themes with user:**
> "I've identified [N] themes. Here's a quick summary — let me know if any should be merged,
> split, or ignored before I go looking for matching ideas."

```
1. [Theme name] — [N] mentions, [sentiment]
2. [Theme name] — [N] mentions, [sentiment]
...
```

---

### Step 4: Surface Insights

For each top theme (top 5):
- Pull 2–3 verbatim representative quotes
- Note accounts or segments mentioned repeatedly (enterprise, power users)
- Flag urgent issues (outages, blockers, compliance, churn signals)

Capability: *summarise feedback into higher-level insights*, using the same filters as above where
the tool accepts them.

---

### Step 5: Match Themes to Ideas

For each of the top 3–5 themes, search the product backlog.

Capability: *search backlog ideas by meaning or keyword.* Inputs that matter: the subscription and
the theme name or keywords. Keep the 5 best matches per theme. If the tool has no per-search limit
or cannot rank by meaning, take what it returns and pick the closest 5 yourself, and say so. If it
caps how many ideas it returns, note the cap.

For each theme, confirm the best match with the user:
> "For theme '[Theme Name]', I found these ideas — which should I link to? Or create a new one?"

If the user wants a new idea, the capability is *create a backlog idea* (a write). Inputs that
matter: the subscription, at least one application, a title and a description; read every field
back to the user and get their yes before submitting. If no connected tool can create ideas, or the
user has not agreed to writes, add the proposed idea (title and description) to the list of changes
for the user to make by hand, as described under "Writes".

---

### Step 6: Link Feedback to Ideas

For each confirmed theme → idea match, the capability is *link a feedback item to an idea* (a
write). Inputs that matter: the subscription, the idea, and the feedback item. If the tool links
one feedback item per call, make one call per item.

Link the most representative 2–3 items per theme. If no connected tool can link, or the user has
not agreed to writes, do not call anything: list each proposed link with the idea's title and ID
and the feedback items' IDs, so the user can make the links by hand, and say that nothing was
written to Pendo.

Report linkage summary:
```
✅ Theme: [Name] → Idea: [Title] (linked 3 feedback items)
📋 Theme: [Name] → Idea: [Title] (proposed, not written: ideaId=..., feedback IDs=[...])
⏭️  Theme: [Name] → No match found, skipped
```

---

### Step 7: Generate the Prioritisation Brief

The brief's content is fixed by the structure below. How it is delivered depends on what the
assistant you are running in can do. Use the highest level available:

1. **Live dashboard.** If you can publish a page that reads Pendo data when it is opened (a hosted
   page or canvas with access to the connector), build the brief as that page: themes as cards with
   their quotes, the linkage summary as a table, escalations highlighted. Show the date the data
   was last read.
2. **Static visual.** If you can produce a rendered page or visual but it cannot fetch data itself,
   build the same layout from this run's numbers and label it as a snapshot with its date.
3. **Markdown.** Otherwise deliver the brief as Markdown, in chat or as a file if the user asks for
   one.

Tell the user which level you used. Never present a snapshot as live.

If another skill or a scheduled run invoked this skill and asked for a specific format (for example
plain text to fold into a digest), return that format and skip the levels above.

#### Report Structure

```markdown
# Weekly Prioritisation Brief
**Date:** [today]  **Period:** [date range]  **Label:** [label or "All"]
**Feedback volume:** [N] items pulled, [N] themes identified

---

## Top Themes This Week

### 🔴 1. [Theme Name] — [N] mentions ([sentiment])

**Summary:** [1–2 sentence synthesis]

**Representative quotes:**
> "[Quote 1]" — [Source/Account], [Date]
> "[Quote 2]" — [Source], [Date]

**Linked to:** [Idea title] ✅ (or "No match — suggest creating idea")
**Urgency flag:** [Yes/No — note if any item signals a blocker or escalation]

---

[Repeat for top 5 themes]

---

## Linkage Summary

| Theme | Idea Linked | Action |
|-------|-------------|--------|
| [Theme] | [Idea title] | Link N items |
| [Theme] | — none — | Create idea |

---

## Suggested Actions

1. [Highest urgency item] — why + owner
2. [Create new idea for theme X] — N mentions, no current idea
3. [Follow up with account Y] — mentioned repeatedly in theme Z

---

## Items Flagged for Escalation

[List any urgency signals: outages, compliance, churn risk, enterprise blockers]
If none: "No escalation-level items this period."
```

If nothing was written to Pendo (see "Writes"), mark the "Linked to" lines and the Linkage Summary
as proposed, and keep the list of proposed links and ideas with their IDs in the brief.

---

### Step 8: Competitive Intel (run every week, immediately after the brief)

The competitive intel pass uses the themes from this week's brief as a lens — the goal is to
understand what direct competitors are doing on the same problems your customers are surfacing,
and to flag anything that links to your existing ideas or represents a net-new strategic signal.

Before 8a, check that `weekly_prio.competitors` has at least one name; if not, follow "If no
competitors are saved" in 8b.

#### 8a: Fetch the Product Conviction Document

Capability: *search the team's document workspace, if one is connected, for the conviction
document for this feature area.* Search for "[product area] conviction" or "[product area] product
brief", then open and read the full document. If the search finds a link to a document held in a
different system, open it with whichever connected tool can read that system. If no document
workspace is connected, ask the user to paste the document, or carry on without it.

From the conviction doc, extract:
- **Core technical bet** (what your product is uniquely doing)
- **Key differentiators** (what competitors can't easily replicate)
- **Out-of-scope items** (things explicitly deferred — these are worth checking whether
  competitors have shipped them in the meantime)
- **Conviction stage** (Exploring / Committing / Executing)

If no conviction doc exists for this area, skip to 8b and use the top themes as the framing
instead.

#### 8b: Competitive Searches

For each direct competitor, run a targeted search framed by the conviction doc's bets.
The point isn't a generic "what is Competitor A doing" sweep — it's "what is Competitor A doing
on the specific problem our conviction doc is trying to solve?"

Capability: *search the web.* If no web search is available, skip Step 8 and say that competitive
research was skipped because no web search was available.

**Competitors to cover every week:** the names saved in `weekly_prio.competitors` (Step 1).
"Competitor A" and "Competitor B" in this file are only examples; never search for them.

**If no competitors are saved:** on an interactive run, ask the Step 1 question now. On a
scheduled or unattended run, skip Step 8 and add one line to the brief and the chat summary:
"Competitive sweep skipped: no competitors saved yet. Run weekly-prio once by hand to set them."
If the saved list is empty because the user said none, skip Step 8 and say "Competitive sweep
skipped: no competitors configured."

For each competitor, search for:
```
"[Competitor] [conviction doc core bet keyword] 2025 OR 2026"
"[Competitor] [product area] release OR launch OR update"
```

**Emerging players — check weekly:**
- YC recent batches: search "YC [product area] [year]" and "site:ycombinator.com [product area]"
- Product Hunt recent launches: search "site:producthunt.com [product area] [current year]"

#### 8c: Synthesise Competitive Findings

For each competitor and emerging player, produce a card with:

1. **What they shipped** — factual, one paragraph
2. **Threat level** — 🔴 HIGH / 🟡 MEDIUM / 🟢 LOW / 👀 WATCH
   - HIGH: directly addresses the same customer pain your conviction doc is solving
   - MEDIUM: adjacent — solves part of the problem or for a different buyer
   - LOW: different audience or meaningfully weaker approach
   - WATCH: early-stage or YC-funded, not a current threat but on the same trajectory
3. **Links to existing ideas** — does this move strengthen or undermine an idea in your backlog?
   If yes, call it out explicitly and suggest updating the idea description to reference it.
4. **Net-new strategic signal** — anything the competitor is doing that your conviction doc
   didn't anticipate and that you should be thinking about now

**Key framing:** always connect competitor moves back to the conviction doc's bets. "Competitor B
launched X" is useless without "...which directly competes with our bet that Y, because Z."

#### 8d: Add the Competitive Findings to the Brief

Add the competitive findings to the brief at the same delivery level you chose in Step 7, as a
"🔍 Compete" section. Each competitor gets a card with threat badge, what they shipped, insight
callouts, and idea linkage or net-new flags. In a live dashboard or static visual, make it its own
tab or section; in Markdown, make it an appendix at the end of the brief.

At the bottom of the Compete section, include a "Net-new things to think about" list for any
strategic signals not in the conviction doc.

---

### Step 9: Present & Summarise

Summarise in chat:
- The #1 feedback theme by volume and its sentiment
- Whether any urgent/escalation items were found
- How many ideas were successfully linked, and how many gaps remain (or, if no write was made,
  how many links are proposed for you to make by hand and that nothing was written)
- The top competitive signal from this week's sweep and its threat level, or the reason the
  sweep was skipped

---

## Tool hints

Names that matched each capability on the Pendo MCP server in **December 2026**. They may have changed
since. Find the tool by its description and read its schema, as described in "How this skill names
tools".

| Capability | Tool name on that date | Things the schema said then |
|---|---|---|
| List subscriptions and applications | `listAllApplications` | Takes no subscription argument; returns every subscription with its apps |
| Read raw Listen feedback | `getFeedbackItems` | Dates and label go inside a filters object; end date is exclusive; at most 30 items; no row-limit argument |
| Cluster feedback into themes | `generateFeedbackTopics` | Same filters object, but no label filter; returns theme name, description and item count only (no quotes or sentiment) |
| Summarise feedback into insights | `getFeedbackInsights` | Same filters object, but no label filter; returns a summary, explanation and supporting quote |
| Search backlog ideas | `getIdeas` | Search terms go in the filters object (a meaning-based term list and an exact-match term list); no limit argument; at most 30 ideas |
| Create a backlog idea (write) | `createIdeaItem` | Needs the subscription, at least one application, a title and a description; its description asks you to read every field back to the user before submitting |
| Link a feedback item to an idea (write) | `linkIdeaAndFeedback` | Needs the subscription, the idea ID and one feedback item ID per call |

Other capabilities in this skill use tools outside the Pendo connector: reading a conviction
document uses whichever document workspace is connected, and the competitive sweep uses web search.

---

## Tips for Best Results

- **Run weekly** — the value compounds when you compare themes week-over-week
- **Widen to 14 days** if a single week returns fewer than 20 items
- **Don't over-link** — 2–3 strong representative items per idea beats bulk-linking
- **Escalation first** — scan for urgency before prioritising by volume
- **Conviction doc is the framing** — competitive searches without it produce noise; with it they
  produce signal. If the conviction doc is stale, flag that to the user too.
- **Threat level escalates fast** — if a competitor ships something you scoped out-of-bounds,
  that's worth flagging even if the conviction stage says "Executing"

---

## Error Handling

- **Low feedback volume**: Widen date range; note in report
- **Row cap reached**: Say how many items came back and what span they cover; if you split the window, say so
- **No conviction doc found**: Use top themes as framing; suggest the user create a conviction doc
- **No matching ideas**: Surface the theme; suggest creating a new idea
- **A call is rejected for its arguments**: Re-read that tool's schema, rebuild the arguments from it, and retry once. If it fails again, report the error text and skip that section.
- **The link or create step is unavailable or fails**: Note it in the report with the idea and feedback IDs for manual linking, and say nothing was written
- **Competitor search returns nothing relevant**: Note "no material moves this week" for that
  competitor — don't skip or hallucinate
- **Themes look too broad**: Ask user to refine the product area filter and re-run clustering
