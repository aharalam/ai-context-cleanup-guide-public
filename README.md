# Clean up your Codex and Claude Code context

Use this guide to find skills you rarely use, remove obsolete instructions, and catch duplicate tool connections. Start with one representative project. Changes to your global settings affect every project on the same account.

**Quick start:** Copy the prompt in Step 1 into a fresh session. Review the findings using Steps 2–4. Approve specific changes in Step 5, then verify them in a second fresh session.

## 1. Take a read-only inventory

Copy this prompt into your coding assistant. Replace the bracketed text with your own priorities.

```text
Audit my Codex and Claude Code setup in read-only mode. Do not install,
edit, disable, uninstall, or delete anything yet.

My main work is [languages, frameworks, projects, and recurring tasks].
Always keep [skills and integrations I rely on]. Preserve built-in,
organization-managed, and default tools, plus anything of uncertain origin.

List active skills by host and plugin, standalone global skills, project
skills, and cached files separately. Identify which entries are visible
in this session. Inspect global and project instructions, startup hooks,
custom rules, and MCP server registrations for duplication or stale references.

Use local metadata first. Ask before reading session history. Do not print
credentials, environment values, private prompts, or raw logs. Identify
anything you cannot inspect.

Return a table with each candidate's name, purpose, evidence, scope,
proposed action, likely impact, and rollback. Give me the exact files and
settings you would change. Stop for my approval.
```

Use these locations as starting points. Check for custom configuration directories and project overrides. A missing file is a valid finding.

| Area | Where to look |
|---|---|
| Codex | `~/.codex/AGENTS.md`, `AGENTS.override.md`, `config.toml`, `rules/`, `skills/`, and `~/.agents/skills/` |
| Claude Code | `~/.claude/CLAUDE.md`, `settings.json`, `rules/`, and `skills/` |
| Project | `AGENTS.md`, `CLAUDE.md`, nested instructions, `.codex/`, `.claude/`, and `.mcp.json` |
| Session | The assistant's available skills and tools, plus any custom instructions in the app's settings |

If you use the Codex CLI, these commands provide a second check. Run them locally and redact sensitive output before sharing.

```sh
codex plugin list
codex plugin marketplace list
codex mcp list
codex doctor
```

Check `codex --help` if your version differs. Record the active skill count, enabled server names, and any existing warnings so you can compare later.

### Optional Claude Code check

[AgentCrew's cc-audit](https://github.com/agentcrew-academy/cc-audit) examines Claude Code settings and recent session logs. Skip it if you only use Codex or cannot authorize local log analysis.

If you choose to use it, review the source and permissions first. Follow the installation instructions for a reviewed revision, verify the destination is `~/.claude/skills/cc-audit/SKILL.md`, then run `/cc-audit` in Claude Code. Record the revision. Keep the results private.

Check how many sessions your version samples and whether its assumed context window matches your model before relying on percentages. The tool alone cannot tell you which Codex skills are valuable.

## 2. Decide what earns a place in global context

| Finding | Suggested action |
|---|---|
| Frequent use, required workflow, or important occasional safeguard | Keep it. |
| Useful for only one project | Consider project-level configuration if the tool supports it. |
| Built-in, managed, or unclear origin | Leave it alone until you confirm ownership. |
| Present only in a cache | Exclude from the active count. Leave the cache alone. |
| Large optional plugin with few relevant skills | Check dependencies, then try disabling it before uninstalling. |
| Two similar names | Compare actual behavior and inputs before deciding they overlap. |

If local history review is permitted, count distinct sessions with explicit invocations or skill-file reads. Exclude catalog listings and the audit itself. Report the date range, number of sessions, and how long the skill was available. A newly installed skill may have had little opportunity to appear.

**Measure carefully.** A skill's catalog entry and its full instructions have different costs. Record visible catalog size separately from files opened during work. A reduction in skill count does not establish a proportional reduction in billed tokens.

## 3. Check duplicate tool connections

For each Model Context Protocol (MCP) server, compare the executable or endpoint, arguments, working directory, account, permissions, and tool set. Compare sensitive settings locally without copying their values into the report.

Two names can launch the same program with different permissions or projects. If both serve the same purpose, keep the registration used by existing workflows. Back up the configuration, disable the other entry after approval, and test a harmless read operation. Leave the underlying application and credentials intact.

## 4. Simplify project instructions

Search for references to retired plugins in startup instructions, agent roles, hooks, roadmaps, and implementation plans. Check nested instructions too. Remove obsolete prerequisites and routine reporting that nobody uses. Archive historical evaluations, label them as historical, and repair links.

Keep owner approvals, security and privacy rules, budget limits, accessibility requirements, and relevant tests. A short replacement for a blanket reading requirement might be:

> Read only the documents relevant to the task. Consult the roadmap for sequencing, the design guide for interface changes, and the security policy for authentication or data access. Run checks appropriate to the change. Obtain independent review for significant architecture or security changes.

## 5. Approve and apply a reversible cleanup

Before editing, record plugin names, versions, sources, and reinstall instructions. Back up affected settings outside the repository in a private location. Check `git status --short` and preserve existing edits, including untracked files. Keep personal inventories and backups out of shared commits.

```text
Apply only these approved changes: [paste the exact items].
Keep these tools and safeguards: [list them].

Back up affected files first and tell me where the backups are. Use the
host's plugin manager for uninstalling plugins. Preserve shared marketplaces,
credentials, unrelated settings, and existing work. Make one category of
changes at a time. Stop if the evidence differs from the audit.

Verify the configuration parses, check documentation links and the diff,
and compare active tools against the baseline. Report changes, checks,
remaining uncertainty, and precise rollback steps. Do not publish or push.
```

### Example of a reversible change

Suppose two server entries point to the same tool. After confirming that their permissions and working directories match, disable the unused entry. In a fresh session, try a read-only operation through the remaining entry. If a workflow depends on the old name, restore the entry and document the dependency.

## 6. Verify in a fresh session

- [ ] Open the same project in a new session and repeat the inventory.
- [ ] Confirm removed plugins and obsolete startup instructions are gone.
- [ ] Check that the skills you rely on still appear and work.
- [ ] Test retained integrations with a read-only operation.
- [ ] Compare diagnostics against the baseline and investigate new warnings.
- [ ] Review the diff for accidental changes, private paths, or credentials.
- [ ] Repeat a typical task and check whether the assistant opens fewer unrelated files.

If something breaks, reverse the last change first. Re-enable the disabled registration, restore only the affected settings from backup, or reinstall the recorded plugin version from its original source. Restore a removed marketplace before reinstalling its plugin. Preserve any intervening edits and repeat the checks in a fresh session.

**Share the guide, keep the audit private.** A useful team summary contains the categories changed, before-and-after counts, and verification results. Leave out session logs, local configuration files, and account identifiers.
