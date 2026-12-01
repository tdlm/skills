# Tracker: Jira (Atlassian MCP)

Read from [SKILL.md](../SKILL.md) once Jira is the tracker. Each step names the
SKILL.md step it serves.

1. **Cloud ID** (Step 0) -- Call `getAccessibleAtlassianResources` and use the Jira site's id.
2. **Project** (Step 0) -- Use the configured default key. If the user names another, call `getVisibleJiraProjects` with `searchString` and confirm it has an **Epic** issue type.
3. **Verify the parent** (Step 1) -- If a key or URL was given, call `getJiraIssue` and check `issuetype.name` matches the level your org puts above epics (usually `Initiative`). If not, tell the user and ask again. Epics can sit directly under an Initiative only where the instance's hierarchy allows it; if `parent` is rejected for hierarchy reasons, report that rather than working around it.
4. **Overlap check** (Workflow 3) -- `searchJiraIssuesUsingJql`, for example `issuetype = Epic AND parent = ABC-28` (or `project = ABC AND issuetype = Epic AND text ~ "keyword"` when standalone).
5. **Optional fields** (Workflow 9) -- Ask once, skip what they don't care about: assignee (via `lookupJiraAccountId`), labels, priority, due date, and any org-specific custom fields (look up IDs with `getJiraIssueTypeMetaWithFields`; never guess `customfield_*` IDs).
6. **Create** (Workflow 9) -- `createJiraIssue` with `projectKey`, `issueTypeName: "Epic"`, `summary`, `description` (markdown), `contentFormat: "markdown"`, `parent` (omit if standalone), and `additional_fields` for step 5. If `parent` is rejected, retry with `additional_fields: { "parent": { "key": "<PARENT-KEY>" } }`. Leave the Epic's Acceptance Criteria field empty.
7. **Link dependencies** -- For each known dependency, `createIssueLink` (use `getIssueLinkTypes` if unsure). For "Blocks", `inwardIssue` is the blocker and `outwardIssue` is the blocked issue.
8. **Return** -- Issue key, clickable URL (`https://<site>.atlassian.net/browse/KEY`), and the parent (or "standalone").
