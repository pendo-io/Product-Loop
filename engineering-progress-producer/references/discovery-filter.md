# Step 3: Discovery filter: only what they'd miss or that builds a trend

Keep only issues the PM **might have missed** or that **contribute to a trend forming across other
producers** (a customer-facing break that matches a 💬 feedback theme; a blocked GA behind a 📈
adoption stall), when those producers ran. **Exclude** what came straight to the PM: issues they're
the assignee/driver on and already acting on, routine auto-transitions (for example auto-resolved on
merge with no story). Discovery, not a standup readout.

**Discovery is a DEVIATION from the plan, not the normal fulfillment of it.** The PM's job is to write
ticket *shells*; engineering's job is to expand, change, and **complete** them. The PM will never
close those tickets, eng will. So "eng refined / advanced / finished a ticket the PM created" is the
**expected division of labor, not a discovery**; surfacing routine on-track progression of the PM's
own planned work would flag every normal ticket as news. Establish the PM's **engagement watermark**
(their most recent history entry or comment) and look at what others changed after it, but that
diff only produces **candidates**. The decisive test is: *is this a departure from what the PM would
expect, or work the PM never planned?* Surface those; set the routine fulfillment aside silently.
What counts as a deviation / unplanned, ranked **bad-news and customer-facing first**:
- **Status regression**: a done or closed item reopened, or moved back toward to-do.
- **A blocker set or lifted by eng**: see the blocked-flag note below; also a new *"blocked by"* link,
  or a comment naming a dependency/slip.
- **Customer impact flipped on**, or a new customer-facing bug filed by eng/QA/support in the PM's area.
- **Re-prioritization**: pulled into (or dropped from) the active sprint or cycle, rank raised,
  priority raised.
- **Risk language in a new comment** the PM hasn't reacted to (*"won't make GA," "harder than expected,"
  "not safe to ship yet," "regression," "P0"*).
- **A brand-new issue the PM didn't create** in their area, **but** a routine planning issue/epic
  spun up by the PM's own program manager or eng is expected workflow; prune it. Surface a net-new item
  only when it's unexpected, customer-facing, or cross-team.
- **A product-consequential DECISION landed (high value: notify, don't accuse).** A change with
  **customer, external, or compliance** implications was made: a scope **cut** or an epic
  **descoped**, a customer-facing bug or story **closed Won't Do** (or not planned, or canceled), or
  a committed item **moved to a later release**. It isn't an explicit *ask* (so not the always-surface 🔴); surface it
  under **🚢 Shipped & in-flight** as a factual heads-up worth the PM's eyes, standalone and composed
  alike (emitted to a composer under `decisions`, Step 6). State **what changed, which issue, who made
  the change, and when**, factually, for example *"[The bulk-edit story](https://<your-tracker>/<issue>)
  was descoped from the Recurring tasks epic by Jordan on Wednesday."* (the issue key appears only
  inside the link, never in the sentence). When there is no history to name who made it (pasted mode,
  or a tracker that doesn't expose it), still report the decision and say **who: unknown** (*"was
  descoped on Wednesday; who made the change isn't in the data"*); never guess a name. **Do not editorialize** ("without
  you," "behind your back," "should have asked"): report the decision and let the PM judge whether
  they want to weigh in. This is often the richest signal on the board: not *is it blocked*, but
  *what got decided.*
- **Eng is explicitly asking Product for review or input: always surface this (the one hard rule).**
  Requires a *direct, product-directed ask*: a **needs-product-input / awaiting-product flag or
  label**, an **@-mention of the PM**, or a comment that clearly **requests product to review, decide,
  or sign off** (*"@PM can you confirm…", "need product's call on X", "waiting on product before we
  ship"*). This overrides the routine-fulfillment set-aside → **🔴 Needs you to act**, whether or not
  the work is on-plan, **unless the issue is closed/resolved** (the ask is moot). Every other signal
  in this list is still subject to the deviation test; this one is not.
  - **Do NOT infer an ask from ambiguous language.** A generic remark that something *should* be
    reviewed or reworked (*"the CSV totals look off for a couple of edge cases, worth someone
    sanity-checking"*) is **not** a product-ask: no named addressee, no request directed at product. Never
    fabricate the ask or claim eng is "waiting on you." Treat such a remark as a **risk comment** under
    the normal deviation test: surface it only if the item is itself a launch-critical / customer-facing
    deviation, and at a softer register (*"eng noted the CSV totals may be off for some edge cases"*), never as
    the always-surface product-ask.
- **Stall / silence near a deadline.** An in-progress item with **no history activity for
  `jira_progress.stall_days` working days (default 5)** while its target date / sprint or cycle end /
  GA approaches: nothing changing *is* the news when it should be moving. Default register is a soft
  *"you should take a look at this,"* **not** a siren; escalate to **🔴** only when the stalled item
  is **critical to a launch and has gone quiet near that launch**.
- **A cross-team dependency**: the PM's feature **blocked by an issue owned by another squad**. Emit
  it as a **candidate marked composer-suppressible**: the PM likely already knows about their own
  blocked-by link, so a composer drops it if the PM's meeting notes, Slack, or weekly update (which a
  composer may read via its own call-notes source setting) show they've already engaged with it.
  Surface only the dependencies the PM has *not* been talking about elsewhere. Standalone, with no
  such notes available, show it and mark it "you may already know about this."

**Set aside the routine; surface the departures.** The PM's own planned work advancing on-track
(shell → refined → built → done, the way it was meant to) is set aside silently; that's eng doing its
job, not news. **One nuance:** a *milestone* the work reaches (a **GA, a launch**) may be included as
brief **context that frames a real deviation** (for example *"Recurring tasks reached general
availability last week, and its follow-up story on skipped dates was just moved out of the sprint"*),
because the milestone is what makes the
deviation legible. Include it as grounding, never as standalone "you shipped this" news. **Bugs are the
clearest kind of unplanned work**: a bug and its fix are usually **eng-filed and eng-handled end to
end**, work the PM never planned or wrote a shell for, so a fix that shipped that the PM never worked
(**especially a customer-facing one**) is exactly the kind of thing they'd miss. The line to hold:
*did this depart from the plan or arrive unplanned?* → surface; *is this just the expected completion
of what the PM already set in motion?* → set aside.

**Weight by deadline proximity and cross-producer corroboration.** Rank against the feature record's
target date, the sprint or cycle end, or a known GA date: a blocker or stall on something **due this
week** outranks one due next quarter (a blocker two days before a launch matters more than the same
blocker a month out). And a
customer-facing break weighs **more** when it corroborates another producer: a tracker bug that
matches a live 💬 call/feedback theme or a 📈 adoption dip is more urgent than one raised in
isolation; carry the cross-link both ways.

> **Workflow realism: don't rely on a status named "Blocked."** Many workflows have **no Blocked
> state**; the blocker signal is a **blocked flag** (Jira's Flagged field, a `blocked` label, a
> blocked relation) plus a comment saying so (for example *"flagging this until the API change it
> depends on is merged"*). Read the blocked flag and blocked-by links, not just
> the status name, or you will miss the most important item on the board. **A flagged item that is
> resolved/done is a *stale flag*, not a live blocker**: the work is closed; note it as housekeeping
> ("flag left on a closed issue") or skip it, never surface it as blocking.
>
> **Read status MEANINGS, not the label's English.** Workflow states are often named in ways that
> mislead a literal read: in some workflows **"Queued" is a to-do state (lined up to be started,
> not lined up to ship)**, and a state like "Done (dev)" can still be waiting on QA. Use the
> tracker's **state category** (Jira `statusCategory`,
> Linear state type, GitHub open/closed plus close reason; see "Reading your tracker") as the ground
> truth for whether something is actually done or still pending; never infer done-ness or
> who-did-what from the status *name*.

> **Author realism: separate humans from bots.** History authors include **automation** (workflow
> automation, scheduled backlog sweeps, bulk clean-ups, CI and sync integrations).
> **Detect bots two ways**: the account type the tracker reports (for example Jira `accountType: app`,
> GitHub `type: Bot` or a `[bot]` login suffix), **or** the display name matches a bot pattern
> (contains "bot", "automation", or "integration", or names a connected tool such as a support-desk
> integration). Account type alone misses some: an integration account can look like a normal user.
> When unsure, don't attribute the change to a person. A bot auto-closing, auto-resolving on merge, or
> sweeping the backlog is **not** an eng *decision* and must never be attributed as one ("eng closed
> X" when a bot did). Treat bot/automation transitions as **noise**: surface them only when a
> **human** then acted on the result (for example a person reopened the bot-closed issue) or the
> bot's change left a real state a human must address. Attribute every surfaced decision/ask to the
> **human** who made it, by name, or say who: unknown when the data doesn't show one.
