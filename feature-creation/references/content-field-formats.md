# Content field formats


**Description for roadmap**:
```
[emoji] **[Product area] | [Feature name] — [value hook ≤10 words]** [emoji]

[2–3 sentences: what changed, why it matters, what it unlocks — plain,
no jargon, no internal process language. Lead with the value shipping
now; keep future-phase mechanics out of this body.]

**Who cares most:** [specific role/persona]

**Resources:**
• [Help article: title](url)   ← only if found, never invent
• [Demo: title](url)           ← only if found
• Questions: #[channel] ← only if Slack is connected and you've
  confirmed the channel exists and is active (look for the area's launch or GTM
  channel, then the general announcements channel);
  otherwise omit this line.
```
If none of the three Resources lines has a verified link or channel,
write `**Resources:** [NEEDS PM INPUT]` instead of the bullets, so the PM
supplies links or defers them in the checklist.
Bold only the title line, "Who cares most:", "Resources:". Value hook is
user-benefit framing, not mechanics. If Discovery phase, append "Note:
This feature is in early Discovery — details will fill in as the team
advances." before "Who cares most."

Emoji by product area (use for `[emoji]` above): keep one emoji per
product area so the roadmap reads consistently, for example 📅 Calendar Sync
· ⏱️ Timesheets · 📋 Plan & Track · 🔁 Recurring tasks · 👥 Workload View ·
🚀 (default, if none fit). Swap in your own areas once.

Drafting rules for the roadmap description:
- **Sources, in priority order:** the PM-written record body or
  Overview, then record properties, then Slack channel messages, then
  the general announcements channel. Never contradict the PM's own text; enrich it
  and keep their framing. If there's no body, no gathered context, and
  no Slack context, mark the field `[NEEDS PM INPUT]` rather than
  writing a thin description.
- **Finding resource links (if Slack is connected):** in the channel
  found above, search for the feature name; the feature name with "help
  article", "KB", or your help-center domain; and the feature name with
  "demo" or "video". A help article is a link on your help-center
  domain; other links on your product's domain are product links, not
  help articles. If you don't know the help-center domain, infer it
  from help links already in the conversation or the tracker, or ask
  once.
- **Links:** always `[Title](url)`, never raw URLs, and only links you
  actually found. If a source gives no title, use the page's own title
  or the feature name (for example "Help article: Recurring tasks").
- **Value hook:** 10 words at most; prefer the PM's own one-liner if the
  record has one. Good: "Spot overbooked teammates before the week starts".
  Bad: "Adds a capacity column to the grid".
- **Lead with shipping value.** Open on what the feature lets the
  customer do now. Mention a future phase only in one short clause, and
  only if it matters to the reader; later-phase mechanics read as
  internal roadmap and date the description once they ship.
- **Who cares most:** a specific role or persona, never just "PMs".
- **Several product areas:** use the first for the title line and all
  of them for the channel search.
- **Tone:** write it like you're telling a smart colleague over coffee.
- **Existing description:** when updating a record whose roadmap
  description already has content, keep it unless the PM asks to
  replace it. In tracker mode, re-check that the field is still empty
  immediately before writing.

**Release Note**: never draft inline. For every Net-new and Enhancement
feature (not Light), call the release-note companion skill with the
feature's ticket reference and whatever context this session already
gathered. Run it now, as part of assembling the checklist, and show the
actual returned draft — not a note that it will run later. If it isn't
installed, tell the PM rather than approximating its format here.

**Product Announcement**: never draft inline. For every Net-new and
Enhancement feature (not Light), call the product-announcement companion
skill with feature name, status/date, value hook, who-cares-most, and
verified resource links already gathered. The status and date are input
only: the date never appears in the announcement copy. Run it now, as part of
assembling the checklist, and show the actual returned draft — not a
note that it will run later. If it isn't installed, tell the PM rather
than approximating its format here.
