# Skills

Harrison's agent skills, and the global instructions he gives every coding agent he uses.

A skill is a folder of instructions that an agent loads when a task calls for it. These skills follow the [Agent Skills](https://agentskills.io) format, so they work in Claude Code, Codex, OpenCode, Pi, Cursor, Gemini CLI, Grok Build and other agents that read that format.

This repository replaces `HMilbradt/ai-context` and its `aiconf` installer.

## Install the skills

Pick one route per agent. Installing the same skills twice in one agent makes each skill show up twice.

### Claude desktop app

This covers chat, Cowork, and Claude Code when it's signed in to the same Claude account.

1. Open **Customize**, then **Plugins**.
2. Choose **Add**, then **Add marketplace**, and enter `HMilbradt/skills`.
3. Install **hmilbradt-skills**.
4. Turn on **Sync automatically** for the marketplace, so new versions arrive on their own.

### Claude Code

```bash
claude plugin marketplace add HMilbradt/skills && claude plugin install hmilbradt-skills@hmilbradt
```

To get new versions automatically, run `/plugin` in Claude Code, open **Marketplaces**, select **hmilbradt** and choose **Enable auto-update**. To update by hand instead:

```bash
claude plugin marketplace update hmilbradt && claude plugin update hmilbradt-skills@hmilbradt
```

Restart Claude Code after an update. Plugin skills carry the plugin's name, so you call one by name as `/hmilbradt-skills:write-plan`.

### Codex, OpenCode, Pi, Cursor, Gemini CLI and others

```bash
npx skills@latest add HMilbradt/skills -g -s '*' -a codex -a opencode -a pi -a gemini-cli -y
```

Swap the `-a` values for the agents you use. Cursor and Grok Build read the same shared folder, so they pick the skills up too.

To update:

```bash
npx skills@latest update -g -y
```

If the update reports nothing to update when there should be, run the install command again. See the [skills CLI](https://github.com/vercel-labs/skills) for every option.

## Skills

| Skill | Use it to |
| :- | :- |
| [write-docs](skills/write-docs/SKILL.md) | Write or edit documentation: READMEs, guides, runbooks, reference pages and agent instruction files. |
| [write-pr](skills/write-pr/SKILL.md) | Write commit messages and PR descriptions that lead with why the change is made, list the alternatives really considered, and say what was and wasn't tested. |
| [write-skill](skills/write-skill/SKILL.md) | Write or improve an agent skill that does one job, loads at the right time, asks only what its user must decide, and is tested on a fresh agent. |
| [write-like-harrison](skills/write-like-harrison/SKILL.md) | Draft standups, Slack messages, updates and notes in Harrison's own voice. |
| [fix-bug](skills/fix-bug/SKILL.md) | Take a bug or issue from its report to a pull request in a fixed order: reproduce it and save proof, write a test that fails because of it, fix the root cause, take the fix out to see the test fail again, then have the change reviewed and open the pull request. Only a fix with no logic of its own, such as framework configuration, goes without a test. Stops with a fixed-format triage report when it can't reproduce the bug, can't find the cause, or two fixes fail. Doesn't merge. |
| [review-change](skills/review-change/SKILL.md) | Review a code change with fresh subagents, each playing a persona picked for what the change touches: always someone breaking it, someone simplifying it and someone checking its tests, plus an attacker, an on-call operator, a caller of the interface and others as they fit. A second round tries to disprove every finding, and only survivors are reported. After fixes, it reviews only what changed since the last review. Can also check someone else's review findings. Changes no files. |
| [challenge](skills/challenge/SKILL.md) | Have an idea, plan, design, decision or document attacked by fresh subagents who each want something different from it, including one who solves the same problem without seeing the proposal. Others then defend it, and you get the objections that survive and a stronger version. Changes no files. |
| [fix-findings](skills/fix-findings/SKILL.md) | Fix the findings of a review with the smallest change each, following the plan, and record what was turned down so the next review doesn't raise it again. |
| [explain-system](skills/explain-system/SKILL.md) | Explain how an existing system works and why it was built that way, in plain words with a diagram, citing where each part lives. |
| [report-status](skills/report-status/SKILL.md) | Answer "what's left?" with a checked list of what's done, in progress, not done and blocked, without starting any work. |
| [grill](skills/grill/SKILL.md) | Settle what a change must do before it's planned or built. It checks the request against the code, then asks only what you alone can decide, in rounds with a recommended answer each, and records the answers. |
| [write-plan](skills/write-plan/SKILL.md) | Plan a software change that someone with no context could follow. It asks what only you can decide, writes why, what changes and what doesn't, and one pull request's worth of steps unless a slice has to ship first, then has `challenge` attack it. Plans are saved locally in `.plans/` and not committed, checked against a fixed format and rendered as an HTML page next to the plan (or served live while you watch), and also put wherever you ask, such as an issue. |
| [design-ui](skills/design-ui/SKILL.md) | Design and build UI that feels calm, spacious and specific to its product. It starts from the project's design system, writes a short direction, builds to a quality floor and checks the real render at desktop and phone width. |
| [implement-plan](skills/implement-plan/SKILL.md) | Build one milestone of a plan from `write-plan`, running every step's check and keeping the plan's progress and decisions current. Stops when the code doesn't match what the plan assumed. |
| [finish-change](skills/finish-change/SKILL.md) | Take a built change to a pull request that's ready to merge: bring the branch up to date, review, fix, run the repository's verification, commit, push, open the pull request, then clear failing checks and review comments. Runs only when you ask it to finish or ship a change. Asks once at the start for what it needs approved, the merge included. |
| [run-plan](skills/run-plan/SKILL.md) | Run a plan's remaining milestones one after another: build each in a fresh subagent, then review, fix, verify, merge, run the plan's deploy steps and close it out before the next starts. Stops at the first milestone that needs a person, a decision or a fix it can't make. Runs only when you ask, because it merges pull requests and deploys. |
| [find-dead-code](skills/find-dead-code/SKILL.md) | Find code, endpoints and features nothing needs any more. It runs a static analyzer such as fallow, then checks each endpoint, job and feature flag for callers, traffic and history, and ranks the candidates with their evidence. Deletes nothing. |
| [audit-patterns](skills/audit-patterns/SKILL.md) | Find where a codebase does the same job in several ways, and where its design makes changes slow or buggy. It uses the history to find what that has cost, says which pattern to keep, and judges each place: leave it, stop it spreading, align it, refactor it or rewrite it. Fresh subagents argue against every recommendation first. Changes no code. |
| [audit-dependencies](skills/audit-dependencies/SKILL.md) | Audit every package, GitHub Action and Docker base image the repository uses, and rank what to remove, replace, consolidate, upgrade or fix. It leads with packages used so narrowly that a built-in or a few lines could replace them, measures what each removal frees, and triages vulnerabilities by whether they ship and are reachable. Changes no files. |
| [retro](skills/retro/SKILL.md) | Look back over agent sessions and list the changes to instructions, skills, checks, scripts and permissions that would have saved you the most effort, each with its evidence. Changes no files. |

## Global instructions

[`global/AGENTS.md`](global/AGENTS.md) is the instruction file Harrison wants every agent to follow on his machines. The skills installer does not handle it. Each agent looks for its global file in a different place, so you link the same file into each one.

Clone the repository once:

```bash
git clone https://github.com/HMilbradt/skills.git ~/code/skills
```

Then link it for each agent you use. Each command replaces the agent's current global file, so back that file up first if you want to keep it.

| Agent | Command |
| :- | :- |
| Claude Code | `ln -sf ~/code/skills/global/AGENTS.md ~/.claude/CLAUDE.md` |
| Codex | `ln -sf ~/code/skills/global/AGENTS.md ~/.codex/AGENTS.md` |
| OpenCode | `ln -sf ~/code/skills/global/AGENTS.md ~/.config/opencode/AGENTS.md` |
| Pi | `ln -sf ~/code/skills/global/AGENTS.md ~/.pi/agent/AGENTS.md` |
| Gemini CLI | `ln -sf ~/code/skills/global/AGENTS.md ~/.gemini/GEMINI.md` |
| Cursor | Cursor has no global file. Paste the contents into User Rules in Cursor's settings. |

Grok Build reads global rules from its own folder, but its docs do not name the file, so it is not listed here yet.

Because these are links, a `git pull` in the clone updates every agent at once:

```bash
git -C ~/code/skills pull
```

The Claude desktop app's chat can't read this file. Paste it into your personal preferences in the app's settings instead.

## Add a skill

Read [AGENTS.md](AGENTS.md). It covers naming, frontmatter, file layout and how to check that the installer finds your skill.

## License

[MIT](LICENSE)
