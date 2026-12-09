# Step 5: Match top themes to ideas, and link (including 5b and 5c)

**Check existing links first.** Each item from the raw feedback read carries `linkedIdeas`. If the
items you read do not carry their linked ideas, read the links from the ideas side instead (each
idea's linked feedback items). Items
already linked to an idea are never linked again and never proposed as links; if most of a theme's
items point at the same idea, treat that idea as the theme's match (it is context, not a new ✅).
Only **unlinked** items are candidates for the linking below.

**Read the full idea backlog first.** Before matching any theme, read every idea in the theme's
product area. Capability: *read backlog ideas, filtered by product area, status, date range, or
search terms.* Read the ideas tool's schema first and use only the parameters it defines. If it has
paging or cursor parameters, call until no further ideas come back. If it caps results with no
paging (the ideas tool returned at most 30 on the date in the hints), read in filter slices: one call per status value
the tool supports (take the values from the tool's own description or results), then
split any slice that hits the cap by date range, halving the range until
each slice is under the cap. Merge by idea `id`. The backlog counts as fully read only when the
merged count equals the area's total, when the tool reports one; otherwise, when every slice came
back under the cap. Check what the date filter actually filters on: if returned ideas were created
outside the requested range, it is not slicing by creation date and can skip ideas, so rely on the
count check. The cached `idea_index` counts only if it was built the same way and is current.
Then match each theme locally against that full list, reading each idea's title and description
against the theme's core ask. The tool's similarity search does not reliably narrow results (it
can return the most recent ideas in the area, none on topic), so treat its output as a hint only,
never as proof that a match does or doesn't exist. An exact keyword-stem search can help surface
candidates.

**If the full backlog can't be read** (no paging and the slices don't add up, a call errors, or a
slice can't be split under the cap), still propose any existing-idea match found in the partial
list, but produce **no new-idea draft** for that run, for any theme. In place of the draft or the
"Create one?" question, say "couldn't check the full idea backlog (read N of M)", with N the
distinct ideas read and M the reported total (or "read N, total unknown" when the tool reports
none). Render it in the standalone digest and append it to `insight` in the structured output.
A match is **confident** only when all three hold: there is exactly one candidate idea, that idea
names the theme's core ask (the thing customers are asking for or reporting, not just the same
area), and no second candidate comes close. Anything else is not confident: treat it as multiple
plausible ideas or no match below. When a theme has a **confident** single match, link the 2 to 3 most representative **unlinked**
feedback items under that theme (capability: *link a feedback item to an idea*, a write; inputs that
matter: the subscription, the idea, and the feedback item; if the tool links one item per call, make
one call per item). Don't bulk-link every item. If every
item under the theme is already linked, there is nothing to link. Otherwise, how the links are applied depends on `auto_link`:

- If `feedback_idea.auto_link` is `true` (typical for scheduled runs feeding a daily digest), link
  without asking.
- Otherwise (the default, and the usual case when run on its own), list the proposed links and ask
  for one confirmation covering all of them before making the links. Unconfirmed
  links go to 🟡 as `pick_idea` staged actions carrying the idea and feedback ids.

If no connected tool can link, or the user has not agreed to writes, make no call: stage each
proposed link as a 🟡 `pick_idea` with the idea's title and ID and the feedback items' IDs, so the
user can make the links by hand, and say that nothing was written to Pendo (see "Writes").

Log every applied link in the run output (idea id, feedback ids, theme) so it can be reverted with
the unlink capability. Report applied links as **✅ Handled for you**, each linked, for example
*"Linked 2 Timesheets items about locking approved weeks to the idea [Lock a timesheet once it's approved](idea_link)."*

Fall back to a **🟡** when judgment is needed: **no** candidate idea in the full backlog (*"no
matching idea for '{theme}'. Create one?"*; with a partial backlog, the "couldn't check" line
above instead), or **multiple** plausible ideas (*"'{theme}' could map to A or B.
Which?"*).

**Draft a new idea for a well-evidenced theme with no match.** Only when the full backlog was
read (above). When a theme has no matching idea and its items come from `feedback_idea.new_idea_min_sources` (default 3) or more **distinct sources**
(counted the same way as Step 4: items sharing a source id, link, or record, or logged from the same
call or meeting, count once), and at least one of those sources is human-written (Step 2), draft
the idea inside the 🟡 instead of the short question. A theme whose sources are all machine-written
gets the short question instead, with the reason. Draft contents:

- **Title** in the customers' own words (from the item text, not internal jargon).
- **Problem**: one or two sentences on what customers can't do or what hurts.
- **Who is affected**: the distinct account count, and the accounts' ARR where it resolves (the
  same exact-id account join as Step 5c; omit ARR when `arr_field` is unset or nothing resolves).
- **Representative quotes**: 2 to 3 real, attributed quotes, each linked to its feedback item.
- **Suggested product area**: the theme's area.

Emit it as a `create_idea` staged action carrying the `draft`. Nothing is created until the user
approves. On approval with a connected tool that can create ideas, use the capability *create a
backlog idea* (a write; inputs that matter: the subscription, at least one application, a title and
a description, and the suggested product area; read every field back to the user before
submitting), then link the representative items, and treat the new idea
exactly like a matched one for the ARR and hyperlink steps below. If no connected tool can create
ideas, or the user has not agreed to writes, hand over the draft as text for the user to create by
hand in their feedback tool, and say that nothing was written to Pendo. A theme under the threshold
keeps the short "Create one?" question.

When the user approves creating an idea from the short question, create it the same way (the
application and the theme's product area), then link the representative items, and treat the
new idea the same way.

**Autonomy boundary (do not blur this):** linking feedback to an *existing* idea may be automatic
(when `auto_link` is on) and is reported as ✅; **creating a new idea is never automatic**. It is
always a 🟡 the user approves first, and only after approval do you create it.
Never narrate a creation as something the producer did on its own.

### 5b. Connect the idea to its feature record: SUGGEST
Only if a feature tracker is configured. A matched Listen idea should map to a **feature record**
via the `feedback_idea.idea_field` property. For each idea that got a confident match in
Step 5, check whether a record in `feedback_idea.feature_tracker` already references it in that
field:

- **Already connected**: nothing to do; note it as context on the theme.
- **Not connected but a feature clearly corresponds** (same area plus title/topic match): stage a
  **🟡** suggestion: *"Idea '{idea}' isn't linked to a feature record. Connect it to '{Feature}'
  by setting {idea_field}? [ Connect ] [ Pick another ] [ Skip ]"*, carrying the feature
  record id, the idea id, and the target field.
- **No corresponding feature**: stage a lighter 🟡: *"Idea '{idea}' has no feature record yet.
  Create or link one?"*

The tracker write stays a **suggestion**, applied only on approval. The feedback-to-idea link is
Step 5; the idea-to-feature link is offered. If `idea_field` can't be resolved or no tracker
is connected, skip this hop and name the gap.

### 5c. Associated ARR (primary: native · fallback: account join)
For each matched or newly created idea, attach its **associated ARR** so themes can be weighed by
revenue, not just volume:

- **Primary (only if available):** if the ideas read returns an idea-level ARR field, read it directly.
  The ideas tool had no idea-level ARR on the date in the hints, so expect the fallback below in practice.
- **Fallback:** gather the idea's associated accounts (the account ids on its votes plus each
  linked feedback item's customer account, attributed per Step 2), then use the capability *look up
  accounts and read an account-metadata field* (the field is `feedback_idea.arr_field`),
  resolving each account **by its exact id**. Account names aren't unique; resolve by id and never
  fuzzy-match on name. Add up the resolved values, **leaving out accounts whose value is empty or zero**, and report
  `ARR resolved for N of M accounts`.
- **Concentration (dynamic):** compute the top account's share of the total; when it is at/above
  `feedback_idea.arr_concentration_threshold` (default 0.5), flag it (for example "most of the linked ARR
  sits with one account (about 60%), so the total isn't a broad signal") so the number isn't over-read.

If neither path resolves, or `arr_field` isn't configured, omit ARR rather than guess.
