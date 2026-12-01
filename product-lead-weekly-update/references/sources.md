# Reading sources

## How this skill names tools

This skill describes each data step as a **capability**: what you need and the inputs that matter.
It does not tell you which tool to call or what its arguments are named, because connectors and
assistants name their tools differently and change them over time.

For every capability:

1. Look through the tools your connected sources expose and pick the one whose description matches
   the capability.
2. Read that tool's current schema before the first call, and build the arguments from it. Never
   guess a tool name or an argument.
3. If no connected tool provides a capability, skip that source, say so in the draft handoff, and
   use whatever the user pastes.

The "Tool hints" table at the end of this file lists names that matched on common connectors at the
time. Treat it as a starting point for step 1, not as an instruction. If a hint and the live schema
disagree, the live schema wins.

Load this when unsure how to read a source. Patterns are listed by source,
not by tool. Every source is optional: if a connector isn't available, skip
that source, say so in the draft handoff, and use whatever the user pastes.

## Meeting notes

Use the meeting-notes connector's query tool with a date filter for the
window (for Notion: query meeting notes with a created-time filter, a
relative value such as the past week, or an exact date range). It usually
defaults to notes where the current user is an attendee or creator, so no
person filter is needed. The query returns a list of notes (title,
attendees, date, URL), not their content. Fetch each note by ID with the
connector's capability to read a page or note by ID to get its summary.
Prefer the summary block; read the transcript only when the summary is
missing, since some fetch tools return the full transcript by default.
Never paste a transcript into the rollup. Cap each meeting at roughly
2,000 tokens of context; summarize longer ones before drafting.

## Feature tracker

Used to derive the team (product areas → features → owners) and to check a
PM's claim against a feature record's status. Search tools often can't
filter by a person or relation field; use the tracker's query tool instead
(for Notion, query a database). Fetch a feature's record only
when a PM update or other source points at it. See `tracker-mode.md` for
the derivation query and Notion filter tips.

## Slack: read a channel in a window

Capability: read recent messages from a channel. Inputs: the channel ID, the
window start and end (Slack timestamps: Unix seconds with a decimal part),
and a limit of 100 messages.

Most connectors cap `limit` at 100. Messages come back newest first. For
high-traffic channels, search instead of reading everything (see below).
Don't list every channel in a large workspace; start from the configured
channels.

## Slack: read a DM

Most Slack connectors accept a user ID in place of a channel ID for DM
history, so no separate conversation ID is needed. Capability: read recent
messages from a channel. Inputs: the user ID, the window start and end, and
a limit of 100 messages.

## Slack: read one thread

Capability: read a thread. Inputs: the channel ID, the parent message
timestamp, and the window start and end.

## Slack: search for mentions of a feature

Capability: search messages across the channels the user can see. Inputs:
the feature name in quotes as the query, the window start and end as Unix
timestamps, and a limit of 20.

Use the tool's date-range inputs rather than dates in the query. The
query supports modifiers such as `in:channel-name`, `from:@user`,
`is:thread`, `has:link`. Search tools differ in how these are passed: some take them inside the query text, others as a separate filter, and a channel may have to be given by its ID rather than its name. Take the form from the tool's schema. Run searches only for the features being covered,
and only after the configured channel reads.

## Slack: resolve a handle (setup only)

Capability: look up a user by name, handle, or email. Take the top match only
if it's an exact email or full-name match; otherwise confirm with the user.

## Slack: send a DM

Capability: send a direct message. Inputs: the user ID as the recipient and
the message text. Use the capability to save a message as a draft instead
only if the user wants to edit the message before it goes out.

## Google Drive

- Read a file: read a document's text, given the file ID.
- Check before reading: read the file's metadata without content
  snippets; if its modified time is before the window, skip the content
  fetch.
- Scan a folder for recent edits: search files with a query such as
  `parentId = '<folder id>' and modifiedTime > '<window start, RFC 3339 UTC>'`.
  The syntax is `parentId = 'X'`, not `'X' in parents`. Use RFC 3339 UTC
  timestamps.

## Confluence

- Read a page: read a Confluence page's content as markdown, given your
  site (its cloud ID; the site URL usually works too) and the page ID.
- Recent edits in a space: search Confluence with a CQL query such as
  `space = '<spaceKey>' and lastmodified > '<YYYY-MM-DD>'`, limit 25.
  Fetch full content only for pages whose titles look relevant.
- If a call fails: retry with the site URL as the site; then try the
  equivalent tool in another loaded Atlassian namespace; then use the
  connector's search and fetch by the returned ID; then skip the source and
  note it in the draft handoff.

## Output size discipline

- Cap each PM update at about 3,000 tokens of body content; summarize
  longer ones internally before synthesizing.
- Cap meeting context at about 2,000 tokens per meeting.
- Read at most 100 Slack messages per channel call (limit 100).
- Don't fetch every feature linked from every PM update; fetch only the
  ones whose status the rollup will explicitly cover.
- Don't fetch every milestone or every comment; fetch only what changed in
  the window.
- For Confluence and Jira, search first, then fetch the few relevant items.

## Tool hints

Names that matched each capability on common connectors in **December 2026**. They may differ on
yours or have changed since. Find the tool by its description and read its schema, as described in
"How this skill names tools".

| Capability | Function name on that date |
|---|---|
| Query meeting notes (Notion) | `notion-query-meeting-notes` |
| Read a page or note by ID (Notion) | `notion-fetch` |
| Query a tracker database (Notion) | `notion-query-data-sources` |
| Create a page in a tracker database (Notion) | `notion-create-pages` |
| Read recent messages from a channel or DM | `slack_read_channel` |
| Read a thread | `slack_read_thread` |
| Search messages across channels the user can see | `slack_search_public_and_private` |
| Look up a user by name, handle or email | `slack_search_users` |
| Send a direct message | `slack_send_message` |
| Save a message as a draft | `slack_send_message_draft` |
| Read a document's text (Google Drive) | `read_file_content` |
| Read a file's metadata (Google Drive) | `get_file_metadata` |
| Search files (Google Drive) | `search_files` |
| Read a Confluence page | `getConfluencePage` |
| Search Confluence with CQL | `searchConfluenceUsingCql` |
