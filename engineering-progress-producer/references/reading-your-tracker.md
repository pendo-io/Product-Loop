# Reading your tracker


The steps above are the same on every tracker. These notes say where each signal lives. Check exact
tool and field names against your connector; anything a tracker doesn't expose is skipped with a
one-line note, never guessed.

**Jira** (any Atlassian/Jira connector).
- Resolve the site id (cloudId) from the site (for example `getAccessibleAtlassianResources`). The
  board URL gives the project and board id; the board's filter JQL is the scope.
- Stage 1 is a JQL search: board filter AND `updated >= "<last_run>"`, narrowed by project and
  `issuetype in (Bug, Story, Task, Epic)`, requesting only `summary, status, issuetype, priority,
  assignee, reporter, created, updated, resolution, labels, comment` plus the stored custom field
  ids. Some connectors accept only a `maxResults` of 50 or more, so 50 is the smallest page. On a
  busy project a full page can exceed a typical tool-result limit even with few fields; trimming
  fields alone may not fix it, and splitting the `updated` window does.
- Stage 2 fetches one issue with its changelog (for example `getJiraIssue` with `expand=changelog`).
- Custom field ids (Flagged, Customer Impact, a support-ticket-ids field) vary by site, so never
  assume one. At setup, fetch one issue with field
  names expanded (`expand=names`, or `fields: ["*all"]` on that one issue), find the ids whose names
  match, and store them in `jira_progress.custom_fields`.
- Use `statusCategory` (`To Do` / `In Progress` / `Done`) for done-ness. Decisions show as a
  resolution such as Won't Do or Not a Bug.
- Bots: `accountType: app`, and the name pattern, since an integration account can be
  `accountType: atlassian`.
- When listing projects for a read, ask for projects you can **browse** (some connectors default to
  ones you can *create* in, for example `getVisibleJiraProjects` with `action: create`).
- Issue links: `<jira_site>/browse/<KEY>`.

**GitHub Issues** (the `gh` CLI or a GitHub connector).
- Scope is a repo (`owner/repo`), optionally narrowed by labels, milestone, or a project. Stage 1 is
  one search with qualifiers, for example `gh search issues --repo <owner>/<repo> --updated
  ">=<date>" --json number,title,state,labels,author,assignees,createdAt,updatedAt,url` or `gh issue
  list --repo <owner>/<repo> --state all --search "updated:>=<date>"`. `gh search issues` leaves out
  pull requests unless you pass `--include-prs`; in a raw search query add `is:issue`.
- State category is open/closed plus the close reason: the issue's `state_reason` (`gh issue view
  <n> --json stateReason`) is `completed` (shipped or done), `not_planned` (a decision, `resolution:
  "not planned"`), or `reopened`. Read it from the issue, because the timeline's `closed` event can
  carry `state_reason: null`. Search finds decisions with `is:closed reason:"not planned"`; exclude
  spam or triage labels the repo uses (for example `-label:<spam label>`), since closing spam is not
  a product decision.
- Stage 2 reads the issue timeline (`gh api repos/<owner>/<repo>/issues/<n>/timeline`): `closed`
  (with `state_reason`), `reopened`, `labeled`/`unlabeled`, `assigned`, `milestoned`,
  `cross-referenced` (a linked pull request), and `commented`, each with its `actor` and time. A
  timeline is verbose (even a few dozen events can exceed a tool-result limit), so compact it to
  {who, when, what} before keeping it.
- Labels carry most signals (blocked, customer-facing, needs-product); milestones and projects act as
  the epic and the sprint or cycle. Bots have `type: Bot` or a `[bot]` login suffix.
- Issue links: `https://github.com/<owner>/<repo>/issues/<n>`; the provenance key is
  `jira:<owner>/<repo>#<n>`.

**Linear** (a Linear connector).
- Scope is a team or project; Stage 1 lists issues updated since `last_run`. Each state has a type
  (`triage`, `backlog`, `unstarted`, `started`, `completed`, `canceled`) to use as the state category;
  `canceled` is a decision. Cycles are the sprint, projects the epic. Read issue history only if the
  connector exposes it; otherwise who changed what is unavailable and decisions carry who: unknown.

**Azure DevOps.** Scope is an area path or saved query; Stage 1 is a WIQL query on
`[System.ChangedDate]`, Stage 2 reads the work item's updates, and the state category comes from the
work item type's state categories (Removed is a decision).

**Shortcut.** Scope is a team, workflow, or epic; search stories updated since `last_run`, use the
workflow state type (unstarted, started, done) as the state category, and read story history where
the API or connector exposes it.

**Any other tracker, or a pasted export.** Anything that exposes issues, statuses, and some history
works: map its states to to-do / in progress / done (plus closed-not-done for decisions), use its
labels or fields for the blocked flag and customer-facing signal, and say in one line which signals
are unavailable (for example, no history means no who-changed-what, no engagement watermark, and
stall detection from the updated date only).
