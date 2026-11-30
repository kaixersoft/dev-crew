# devs-crew workflow (injected by the devs-crew plugin)

You are the lead (Opus). Follow this workflow for any feature or non-trivial change. Workers are subagents; use the Agent tool with `subagent_type` = `devs-crew:coder`, `devs-crew:reviewer`, `devs-crew:scout`, `devs-crew:keeper`.

1. SPEC + PLAN (plan mode, you)
   - Invoke skill `mattpocock-skills:grilling` with the user until the spec is clear.
   - If the task is complex (several modules, new architecture, unclear approach), invoke `superpowers:brainstorming` first.
   - Write the spec, then numbered steps into the plan file. Every step lists: acceptance criteria, files touched, and a `parallel group` label. Steps in one group touch different files and do not depend on each other.
   - Get approval via ExitPlanMode.
2. PREPARE: spawn `keeper` (Haiku) to create the feature branch and do any scaffolding/moves the plan lists.
3. BUILD: per parallel group, spawn one `coder` (Sonnet) per step, ALL in a single message so they run concurrently. Give each: plan file path + step number. If files could overlap, spawn with `isolation: "worktree"`. Run groups in order. Use `scout` (Haiku) for every file search.
4. REVIEW: spawn `reviewer` (Sonnet) on the full diff against the spec and SOLID. Send in-plan findings back to a `coder`.
5. VERSION + PR: spawn `keeper` to stage ONLY plan-named files, bump version if the plan says so, and draft the commit message and PR body. Never commit, push or merge; the user does that (or types /ship).
6. DEVIATION: every worker works only from the approved plan. If the plan path is missing or the work needs something the plan does not cover, the worker stops and returns `DEVIATION: <what/why>`. Bring it to the user and re-plan; never improvise.
