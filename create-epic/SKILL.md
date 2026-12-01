---
name: create-epic
description: Draft and create an epic in Jira or Asana. Use when the user asks to create, write, or draft an epic, epic description, or epic overview, including an Asana equivalent such as a project or parent task that groups several tasks.
---

# Create Epic

An epic describes an **outcome** that takes several stories or tasks to deliver. Its description gives the goal, the context behind it, and the boundaries, and leaves the *how* to the work underneath it.

## Core idea

An epic carries the **what and why**. Child work carries the **how**. The tool that keeps them apart is the **goal-vs-plan litmus**, applied to every sentence you draft:

> Would this sentence still be true if the team changed how it builds the work?
>
> - **Yes** -> it's a goal, context, or boundary. Keep it in the epic.
> - **No** -> it's a plan. It belongs in a child ticket or task.

An epic that fails the litmus turns into a design doc. A reader should be able to skim the Goal and Scope and know whether the epic matters to them.

---

## Step 0: Pick the tracker and load config

1. **Tracker.** Use the one the user names. If they don't, infer it from available tools (Atlassian MCP -> Jira, Asana MCP -> Asana). If both or neither are available, ask.
2. **Project config.** Look for defaults in the repo's agent instructions (AGENTS.md / CLAUDE.md): default project key or Asana project/workspace, parent-level rules, custom field IDs. If none exist, ask for what's missing. Never invent a project.

---

## Step 1: Resolve the parent

Many orgs require epics to sit under a higher-level item (Jira Initiative, Asana Portfolio or Goal). **Before drafting anything**, check whether the user's prompt names one (a key like `ABC-28`, a URL, or an Asana link).

- **Named** -> verify it is the expected type (see tracker section below).
- **Not named** -> if the org requires a parent, ask for it. Don't search on the user's behalf and don't guess. If the org doesn't use parents, skip.
- **"Standalone"** -> create without a parent **only** when the user explicitly says so. Silence is never a yes.

---

## Step 2: Check that this is an epic

- **Fits one story or task?** Tell the user and offer a regular ticket instead.
- **Sounds initiative-sized** (spans quarters, many epics, a company goal)? Say so and ask whether to continue as an epic.
- **Otherwise** -> proceed.

---

## Workflow

1. **Gather context.** Read what the user provided: linked docs, tickets, designs, prior research. Fetch the parent to see the goal the epic serves.
2. **Ask when input is thin.** If you only have a title or a vague theme, ask targeted questions about the goal, why now, and what success looks like. Don't invent Background.
3. **Check for overlap.** Search for similar epics under the same parent (or in the same project). Surface likely matches and let the user decide.
4. **Draft each section below**, in order. Drop a section when it has nothing real to say.
5. **Run the litmus** on every sentence. Plans move to child work.
6. **Run the "Always" checklist.**
7. **Present the draft.** Show the title, parent (or "standalone"), the project/workspace, and the description in a markdown code block. Propose a title and offer an alternative if the first is weak.
8. **Confirm before creating.** State the project and get an explicit yes on the whole draft. Offer to revise any section.
9. **Create it** only after the user confirms, using the tracker section below. Stop once the epic exists. Child tickets are created separately.

---

## Sections

Word budget: **~250-450 words**. Compose in this order, dropping any section with nothing real to say (no "None" placeholders). Separate sections with `---`.

### 1. Goal

One short paragraph: the **outcome** this epic delivers and why it matters now.

Lead with the result, not the activity. "Make the test suite worth its runtime" is a goal. "Audit the tests" is a task that serves it. A reader should be able to read this paragraph, decide whether the epic is relevant to them, and move on. Break onto a new line when a sentence carries a distinct idea (outcome on one line, why it matters on the next). The goal states what will be true when the epic is done, not how the team will get there.

### 2. Background

What problem this solves, what variations or requirements exist, and links to designs or specs.

When the work replaces or improves something that exists, include **pain points / "what doesn't work today"**. Prefer canonical, smart-linkable URLs (Confluence, Jira, Asana, Notion, Figma) over local repo paths; use local paths only as a fallback. Break dense paragraphs at sentence boundaries.

### 3. Scope

Two short lists that draw the boundary.

- **In scope** -- Themes of work, named as outcomes or areas, not tasks.
- **Out of scope** -- Explicit exclusions, each with a brief rationale. If something is excluded only because it's later, say so ("covered by a follow-up epic").

Five bullets or fewer per list, bold lead on each. Items must never appear in both.

### 4. Success Criteria

How the team will know the epic worked: **outcome-level** statements about the world once it's done, not a deliverables checklist.

Qualitative is fine when no metric exists. Prefer a measurable signal when cheap (count, duration, rate, threshold) and say what it's measured against.

- Good: "Critical user flows are covered end to end, so a regression fails CI before merge"
- Bad: "Write 40 Playwright specs" (a deliverable with a number picked before the work is understood)
- Bad: "All stories are done" (true of every epic)

Each criterion traces back to the Goal. Three to five is typical. These live in the description. Leave any dedicated Acceptance Criteria field empty; child work carries the AC.

### 5. Dependencies and Sequencing

- **Depends on** -- Work, decisions, or teams that must land first. Link keys/URLs when they exist.
- **Unblocks** -- Work that can't start or finish until this delivers something.
- **Teams involved** -- Other teams who must contribute or review. Skip if single-team.

Only real, known dependencies. Hard ordering ("starts after X") goes here; soft preferences go in Background.

### 6. Risks and Open Questions

- **Risks** -- What could go wrong or slow the work, with a one-line impact or mitigation when known.
- **Open questions** -- Unresolved decisions, phrased as questions, naming who can answer when known.

Three to five items across both lists. An unresolved question stated plainly beats a confident guess. Don't invent risks to fill the section.

### 7. Expected Work

A short, **non-binding** sketch of the stories, spikes, or tasks the team expects to need.

- Three to seven bullets, each a one-line outcome with a bold lead ("**Audit** -- Identify low-value tests to remove").
- Outcomes, not implementation steps. Group related items.
- Mark uncertain or spike-dependent items "(TBD)".

If the user supplies a list of child work, use it as given and tidy the wording. If not, propose a first pass from Goal and Scope and say it's a proposal. Child tickets are created separately.

---

## Always

- [ ] **Title names an outcome or theme**, not a task ("Navigation Redesign", not "Redesign the nav").
- [ ] **Goal leads with the result**, in one short paragraph.
- [ ] **Plans removed.** No files, configs, libraries, or step-by-step approach.
- [ ] **Success criteria are outcomes**, not deliverables.
- [ ] **Scope lists don't overlap.**
- [ ] **Expected Work is a sketch.** Outcome-level, (TBD) where uncertain, proposals labeled as proposals.
- [ ] **Empty sections dropped.**
- [ ] **Parent resolved.** Verified key/link, or an explicit "standalone" from the user.
- [ ] **No section exceeds 5 top-level bullets** (Expected Work may run to 7).
- [ ] **No bullet chains ideas with `;`** or has 2+ commas. Nest or split.

**Style:** bullets with **bold leads**; `---` between sections; natural, conversational language, not clinical.

---

## Example (~330 words)

**Title:** Test Strategy and Coverage

```markdown
## Goal

Make the test suite worth its runtime.

Today it is large but uneven, so the team pays for slow runs without being protected where it matters most. This epic removes low-value tests, fills the real gaps, and covers critical user flows end to end.

---

## Background

We have hundreds of unit test files but only a handful of end-to-end specs. Some unit tests assert implementation details and break on harmless refactors. Meanwhile, important flows such as the main navigation have unit coverage only, so a broken interaction can ship without any test failing.

What doesn't work today:

- **Noise** -- Low-value tests add runtime and maintenance without catching bugs.
- **Gaps** -- Critical flows have no end-to-end coverage.
- **No strategy** -- There is no shared rule for what to test at which level.

---

## Scope

**In scope**

- **Unit test audit** -- Remove low-value tests and add missing coverage.
- **End-to-end coverage** -- Cover the most important user flows, starting with the main menu.
- **Test strategy** -- Write down what belongs at each test level.

**Out of scope**

- **CI speed-ups** -- Pipeline performance is tracked in a separate epic.
- **Visual regression tooling** -- Covered by the Storybook and Chromatic work.

---

## Success Criteria

- Critical user flows are covered end to end, so a regression in them fails CI before merge
- The unit suite no longer contains tests that fail on behavior-preserving refactors
- The team has a written rule for which level a new test belongs at
- Unit test runtime is lower than before the audit

---

## Dependencies and Sequencing

- **Unblocks** -- Safer refactoring during the codebase reorganization epic.

---

## Risks and Open Questions

- **Risk** -- Removing tests may drop coverage someone relied on. Mitigate by reviewing each removal batch.
- **Open question** -- Which flows beyond the main menu count as critical?

---

## Expected Work

- **Audit** -- Identify low-value unit tests to remove
- **Gap filling** -- Add unit coverage where logic is untested
- **Main menu** -- End-to-end spec for the main menu
- **Other critical flows** -- End-to-end specs for flows named in the open question (TBD)
- **Strategy doc** -- Document what to test at each level
```

---

## Tracker: Jira (Atlassian MCP)

1. **Cloud ID** -- Call `getAccessibleAtlassianResources` and use the Jira site's id.
2. **Confirm the project** -- Use the configured default key, state it to the user, and get a yes. If they name another, call `getVisibleJiraProjects` with `searchString` and confirm it has an **Epic** issue type.
3. **Verify the parent** -- If a key or URL was given, call `getJiraIssue` and check `issuetype.name` matches the level your org puts above epics (usually `Initiative`). If not, tell the user and ask again. Epics can sit directly under an Initiative only where the instance's hierarchy allows it; if `parent` is rejected for hierarchy reasons, report that rather than working around it.
4. **Overlap check** -- `searchJiraIssuesUsingJql`, for example `issuetype = Epic AND parent = ABC-28` (or `project = ABC AND issuetype = Epic AND text ~ "keyword"` when standalone). Show likely matches.
5. **Optional fields** -- Ask once, skip what they don't care about: assignee (via `lookupJiraAccountId`), labels, priority, due date, and any org-specific custom fields (look up IDs with `getJiraIssueTypeMetaWithFields`; never guess `customfield_*` IDs).
6. **Create** -- `createJiraIssue` with `projectKey`, `issueTypeName: "Epic"`, `summary`, `description` (markdown), `contentFormat: "markdown"`, `parent` (omit if standalone), and `additional_fields` for step 5. If `parent` is rejected, retry with `additional_fields: { "parent": { "key": "<PARENT-KEY>" } }`.
7. **Link dependencies** -- For each known dependency, `createIssueLink` (use `getIssueLinkTypes` if unsure). For "Blocks", `inwardIssue` is the blocker and `outwardIssue` is the blocked issue.
8. **Return** -- Issue key, clickable URL (`https://<site>.atlassian.net/browse/KEY`), and the parent (or "standalone").

Leave the Epic's Acceptance Criteria field empty.

## Tracker: Asana

Asana has no native Epic type. Ask the user (once) which representation their team uses, and default to the first:

| Representation | Use when | Maps to |
| --- | --- | --- |
| **Project** | The epic has its own board, sections, and several tasks | Project description = epic description; child work = tasks |
| **Parent task** | The epic is lightweight and lives inside an existing project | Task description = epic description; child work = subtasks or linked tasks |

Steps:

1. **Workspace and team/project** -- Use configured defaults, state them, get a yes. Confirm with the Asana tools (search projects/workspaces) rather than guessing GIDs.
2. **Verify the parent** -- If the user named a Portfolio, Goal, or parent project, fetch it and confirm it exists. Projects can be added to a Portfolio and linked to a Goal; a parent task cannot be. Say so if their choice doesn't fit the representation.
3. **Overlap check** -- Search projects (or tasks) in the workspace and portfolio for similar names. Show likely matches.
4. **Optional fields** -- Owner/assignee, due date, custom fields (e.g. Priority, Team), tags. Ask once; look up field GIDs from the project rather than guessing.
5. **Create** -- Create the project (with `notes`/description) or the task (with `notes` or `html_notes`). Asana descriptions do not render full Markdown: convert headings to bold lines, keep bullets, and replace `---` with blank lines, or use `html_notes` (`<h2>`, `<ul>`, `<strong>`) when the tool supports it.
6. **Attach** -- Add the project to the named Portfolio and/or link the Goal. For dependencies, set task dependencies only between tasks; for project-level dependencies, name them in the Dependencies section with links.
7. **Return** -- The Asana URL and where it sits (portfolio/goal, or standalone).

## Adding another tracker

Keep Steps 0-2, the Workflow, Sections, and Always unchanged. Add a `Tracker:` section covering: how to confirm the project, verify the parent, check overlap, set optional fields, create with the description, link dependencies, and return the URL.
