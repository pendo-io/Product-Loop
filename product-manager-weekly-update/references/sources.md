# Reading sources

Load this when unsure how to read a source. Patterns are listed by source,
not by tool. Every source is optional: if a connector isn't available, skip
that source, say so in the draft handoff, and use whatever the user pastes.

## How this skill names tools

This skill describes each data step as a **capability**: what you need and
the inputs that matter. It does not name the tool to call or its arguments,
because connectors differ in their tool names and argument shapes.

For every capability:

1. Find the connected tool whose description matches the capability.
2. Read that tool's current schema before the first call, and build the
   arguments from it. Never guess a tool name or an argument.
3. If no connected tool provides the capability, skip that step, say so,
   and carry on with the rest.

The "Tool hints" table at the end of this file lists names that matched on
common connectors at one point in time. Treat it as a starting point; the
live schema wins.

## Meeting notes

Query the meeting-notes source with a date filter for the window (for
Notion: a meeting-notes query with a `created_time` filter, relative value
`the_past_week`, or an exact date range). It usually
defaults to notes where the current user is an attendee or creator, so no
person filter is needed. The query returns a list of notes (title,
attendees, date, URL), not their content. Read each note's text by ID (a document read) to get its summary.
Prefer the summary block; read the transcript only when the summary is
missing, since some fetch tools return the full transcript by default. Cap
each meeting at roughly 2,000 tokens of context; summarize longer ones
before drafting.

## Feature tracker

Read the features the user owns by filtering on the owner field recorded in
config (`features.owner_field`). Search tools often can't filter by a
person or relation field; query the tracker database instead. Read a feature's record to read its
properties, milestones, and body. Only fetch milestones whose dates fall in
the window or whose status changed. See `tracker-mode.md` for Notion
filter tips.

## Slack: read a channel in a window

Read recent messages from a channel. Inputs that matter: the channel ID, the
window start as a Slack ts string (Unix seconds with a decimal part), the
window end as a Slack ts string, and a limit of 100.

Most connectors cap the limit at 100. Messages come back newest first. For
high-traffic channels, search instead of reading everything (see below).
Don't list every channel in a large workspace; start from the configured
channels.

## Slack: read a DM

Use the same read-recent-messages capability. Most Slack connectors accept a
user ID in place of the channel ID for DM history, so no separate
conversation ID is needed. Inputs: the user ID, the window start, the window
end, and a limit of 100.

## Slack: read one thread

Read a thread. Inputs that matter: the channel ID, the parent message ts,
and the window start and end.

## Slack: search for mentions of a feature

Search messages across channels the user can see. Inputs that matter: the
query (the feature name in quotes), the window start as a Unix timestamp, the
window end as a Unix timestamp, and a limit of 20.

Use the search tool's date-range inputs rather than dates in the query. The
query supports modifiers such as `in:channel-name`, `from:@user`,
`is:thread`, `has:link`. Search tools differ in how these are passed: some take them inside the query text, others as a separate filter, and a channel may have to be given by its ID rather than its name. Take the form from the tool's schema. Scope each search to the configured and watched
channels with an `in:` modifier, one search per channel (for example
`"\"<feature name>\" in:#channel-a"`); search the whole
workspace only when the user asks, since generic feature names pull in
unrelated threads. Run searches only for the features being covered, and
only after the configured channel reads. Apply the same keep rule and
content filter to search results as to channel reads.

## Slack: resolve a handle (setup only)

Look up a user by name, handle, or email. Take the top match only
if it's an exact email or full-name match; otherwise confirm with the user.

## Slack: send a DM

Send a direct message to the user ID, with the text as the message. Save the
message as a draft instead only if the user wants to edit it before it goes
out.

## Google Drive

- Read a file: read a document's text by file ID.
- Check before reading: read the file's metadata by file ID, without content
  snippets; if its modified time is before the window, skip the content
  fetch.
- Scan a folder for recent edits: search files with a query such as
  `parentId = '<folder id>' and modifiedTime > '<window start, RFC 3339 UTC>'`.
  The syntax is `parentId = 'X'`, not `'X' in parents`. Use RFC 3339 UTC
  timestamps.

## Confluence

- Read a page: read a Confluence page by page ID, giving your site's cloud
  ID (the site URL usually works too) and asking for markdown.
- Recent edits in a space: search Confluence with a CQL query
  `space = '<spaceKey>' and lastmodified > '<YYYY-MM-DD>'`, limit 25.
  Fetch full content only for pages whose titles look relevant.
- If a call fails: retry with the site URL as the cloud ID; then try the
  equivalent tool in another loaded Atlassian namespace; then use the
  connector's search and fetch by the returned ID; then skip the source and
  note it in the draft handoff.

## Output size discipline

- Cap meeting context at about 2,000 tokens per meeting.
- Read at most 100 Slack messages per channel call.
- Don't fetch every milestone or every comment; fetch only what changed in
  the window.
- For Confluence and Jira, search first, then fetch the few relevant items.

## Tool hints

December 2026. Names that matched on common connectors at that time; they
may differ on yours.

| Capability | Name it matched |
|---|---|
| Query meeting notes by date | `notion-query-meeting-notes` |
| Read a document or note's text (Notion) | `notion-fetch` |
| Query a tracker database | `notion-query-data-sources` |
| Read recent messages from a channel or DM | `slack_read_channel` |
| Read a thread | `slack_read_thread` |
| Search messages across channels the user can see | `slack_search_public_and_private` |
| Look up a user by name | `slack_search_users` |
| Send a direct message | `slack_send_message` |
| Save a message as a draft | `slack_send_message_draft` |
| Read a document's text (Google Drive) | `read_file_content` |
| Read a file's metadata | `get_file_metadata` |
| Search files in a folder | `search_files` |
| Read a Confluence page | `getConfluencePage` |
| Search Confluence with CQL | `searchConfluenceUsingCql` |
| Create a page in a tracker database | `notion-create-pages` |
