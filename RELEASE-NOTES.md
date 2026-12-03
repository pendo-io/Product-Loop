# Release notes

## 0.3.0

### Skills find their tools by what they do, not by name

Seven skills used to name the exact connector tools and arguments to call. When a connector renamed a tool or changed an argument, the skill failed, and an assistant with a differently named connector could not run it at all. These skills now describe each data step as a capability: what is needed and the inputs that matter. The assistant finds the matching tool, reads its current schema and builds the call from that. An eighth, `launch-watch`, keeps its exact calls on purpose and gains guidance for when they change.

| Skill | What changed |
|---|---|
| `funnel-dropoff-investigator`, `friction-finder`, `pulse`, `weekly-prio`, `feedback-idea-producer` | Every Pendo data step is described as a capability. A "Tool hints" table at the end lists the tool names that matched in December 2026. |
| `product-manager-weekly-update`, `product-lead-weekly-update` | Every chat, document and tracker step in `references/sources.md` and `references/tracker-mode.md` is described as a capability, with the same kind of hints table. Your saved settings are unchanged. |
| `launch-watch` | Still names its Pendo calls exactly, because the dashboard page repeats them. A new section says what to do when a name or argument has changed. Where the dashboard template can't be used, the skill now builds the page itself as a dated snapshot, without refresh, export or history, and says so. |

**What you will notice**

- **A missing tool no longer stops the run.** The skill skips that section, names what was missing and carries on. (`launch-watch` already marked a failed section unavailable; that is unchanged.)
- **A rejected call is retried once** after the skill re-reads the tool's schema.
- **Skills that write to Pendo work without write access.** When no tool can link feedback or create an idea, or you have not agreed to writes, `weekly-prio` and `feedback-idea-producer` list the proposed changes for you to make and say that nothing was written.
- **Reports use the best form your assistant supports.** `funnel-dropoff-investigator`, `friction-finder`, `pulse` and `weekly-prio` deliver a live dashboard where a published page can read Pendo, a dated snapshot where it cannot, and Markdown otherwise. They tell you which one you got. A skill or scheduled run that asks for a specific format still gets that format.
- **`friction-finder` no longer always answers in plain text.** It follows the same three forms.

### Cleaner inputs

- **`weekly-prio` and `pulse` set aside empty feedback items.** Items that an integration created with no feedback in them (only a meeting title, a greeting or nothing) are left out before themes are counted. The skill says how many it set aside.
- **`friction-finder` leaves out catch-all pages.** A tagged page that covers most of the application is kept out of the ranking and listed as set aside, so the top hot spot is a real screen.
- **`funnel-dropoff-investigator` skips idle sessions.** It picks the least active replays at or above about 5% activity, so tabs left open are not offered as stuck users.
- **`pulse` reads frustration from usage data.** Rage clicks, error clicks and u-turns come from the page and feature usage figures. Where only event counts are available, it reports those and says so.

### Smaller behaviour changes

- **`funnel-dropoff-investigator`: long journeys are measured in segments.** When the funnel tool allows fewer steps than the journey has, the skill runs overlapping funnels, joins them on the shared step and says so in the report.
- **`funnel-dropoff-investigator` and `weekly-prio` no longer save a Markdown file by default.** The report is delivered in the form your assistant supports; ask for a file if you want one.
- **`weekly-prio`: more than one feedback call when the tool caps results.** The skill still aims for up to 100 items. When one call returns fewer, it may split the window into shorter date ranges and join the results, and it states the count and the span covered.
- **`weekly-prio`: competitor list without a config file.** Where the assistant can't read or write `config.json`, the skill asks for your competitors at the start of each interactive run and uses them for that run only.
- **`weekly-prio`: new ideas are proposed, not created, without write access.** The same read-only rule that covers linking covers creating an idea.
- **`weekly-prio`: a named product area is looked up.** When you name a product area and the connector can list areas, the skill resolves the name there and asks which one you mean if several match.
- **`weekly-prio`: the competitive section follows the report.** It is added as a section of the dashboard or snapshot, or as an appendix in Markdown, and is skipped with a note when the assistant has no web search.
- **Weekly updates: search scoping depends on the tool.** A channel or author filter may go in the query text or in a separate filter, and a channel may need its ID.
- **`weekly-prio` and `pulse`: thresholds count real feedback.** The "fewer than 10 items" check in `weekly-prio` and the 5-item check in `pulse` apply to what remains after empty items are set aside.
- **`funnel-dropoff-investigator`: the fixed activity-percentile setting is gone.** The skill used to ask the replay tool for the 20th activity percentile. It now asks for lower-engagement sessions in whatever way the tool allows and picks the least active ones itself.
- **Dates follow the tool.** Where a skill used to assume an end date was exclusive, it now checks the tool's schema and sets the end date to match.
- **`pulse`: order of frustration sources.** Usage figures come first. A tracked-issues tool is used only when its description says it covers page and feature frustration. In the replay fallback, when the tool can't rank by severity, the skill ranks sessions by their number of frustration events and says so.
- **`pulse`: theme counts are labelled.** When the clustering tool counts insights and not feedback items, the skill says which it is reporting, or counts the items itself.
- **`feedback-idea-producer`: existing links can be read from the idea side.** When feedback items come back without their linked ideas, the skill reads each idea's linked feedback items.

**What to do**

Update the plugin. There is nothing to migrate.

## 0.2.0

### Two daily-digest skills have new names

The old names made it hard to tell which skill did what: the conductor that runs your daily digest was called `daily-digest-conductor`, and the skill that writes it was called `attention-radar`. They now match their jobs.

| Old name | New name | What it does |
|---|---|---|
| `daily-digest-conductor` | `daily-digest` | Runs your daily skills and posts the digest |
| `attention-radar` | `digest-composer` | Writes the digest from the producers' output |

**What happens when you update**

- **Your settings move over on their own.** The first `daily-digest` run renames the skills in your saved config. It saves a backup first, `config.pre-rename.bak.json` (and `activity-log.pre-rename.bak.jsonl`), in the same `.daily-digest/` folder. Later updates never overwrite these two files. The folder, your report name and your digest settings stay as they are.
- **The old names still work for this release.** `daily-digest-conductor` and `attention-radar` are now short stubs that hand off to the new skills. They will be removed in the next release.
- **You still get one digest a day.** Your existing scheduled task keeps working through the stub until you move it. Once a `daily-digest-daily` task exists, the old task stays silent.

**What to do**

1. Update the plugin.
2. Move your scheduled task. On your next run with you present, `daily-digest` offers to do this for you: it registers `daily-digest-daily` at your usual time and then removes `daily-digest-conductor-daily`. If you'd rather do it by hand, create a new daily task with the prompt in `daily-digest/references/scheduling.md`, then delete the old `daily-digest-conductor-daily` task.
3. If you call either skill by name, use the new name.

If anything looks wrong after the update, restore `config.pre-rename.bak.json` over `config.json` in your `.daily-digest/` folder.

The `competitor-release-producer` and `support-trends-producer` install checks accept the composer under either name, so a setup that hasn't updated every skill yet keeps working.
