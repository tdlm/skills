# Tracker: Asana (default)

Read from [SKILL.md](../SKILL.md) once Asana is the tracker. Each step names the
SKILL.md step it serves.

## Learn the workspace's conventions

Asana has no native Epic type, so each workspace has its own convention. Learn it from existing epics before drafting, and copy it instead of imposing the defaults below. A repo's AGENTS.md / CLAUDE.md or the user overrides what you find.

1. **Workspace** -- Call `get_me`. Use the only workspace automatically. If there are several, ask by name, never by GID.
2. **Find existing epics** -- `search_objects` with `resource_type: task` and the query `[Epic]`, then `epic`. Read the two or three most recent with `get_task`.
3. **Copy what they share:**
   - **Representation** -- A top-level parent task with subtasks, or a project.
   - **Title** -- Any tags or prefixes, such as `[Team] [Epic] <outcome>`, and how subtask titles are prefixed.
   - **Home project and section** -- Where the epics live, including any second project they're multi-homed in. Propose the same ones.
   - **Parent** -- Whether they sit under a task, portfolio, or goal, or at the top level.
   - **Section names** -- If they use their own headings (for example "Summary" for Goal, or "Acceptance criteria" written as `Given ..., when ..., then ...` for Success Criteria), use those names and that form. Keep the content rules from SKILL.md.
   - **Custom fields** -- Which ones they set, and to what.
4. **No existing epics?** -- Fall back to the defaults: a top-level parent task, a plain outcome title, no parent, SKILL.md's section names, and the user as assignee. Ask which project it goes in.

State what you learned when you present the draft, so the user can correct it.

## Steps

1. **Workspace and project** (Step 0) -- Use what you learned. If the user names another project, find it with `search_objects` (`resource_type: project`) rather than guessing GIDs.
2. **Parent** (Step 1) -- Follow the learned convention. If the user names a parent, fetch it and confirm it exists. Projects can join a Portfolio or link to a Goal; a parent task cannot. Say so if their choice doesn't fit.
3. **Overlap check** (Workflow 3) -- Reuse the step 2 search, narrowed with a keyword from this epic, and scan open epics in the home project.
4. **Optional fields** (Workflow 9) -- Ask once about assignee (default: the user), due date, tags, and the custom fields existing epics set, suggesting the values they use. Read option GIDs from the project's custom field settings; never guess them.
5. **Create** (Workflow 9) -- Create the task (or project) with `notes` or `html_notes`, the project(s) and section, and the assignee. Asana descriptions do not render full Markdown: convert headings to bold lines, keep bullets, and replace `---` with blank lines, or use `html_notes` (`<h2>`, `<ul>`, `<strong>`) when the tool supports it.
6. **Attach** -- Add a project to its Portfolio or Goal if named. Set task dependencies only between tasks. For anything else, name the dependency in the Dependencies section with a link.
7. **Return** -- The permalink and the project(s) and section it sits in.
