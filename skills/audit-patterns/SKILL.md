---
name: audit-patterns
description: Find where a codebase does the same job in several different ways, and where its design is what makes changes slow or buggy, then judge whether each place should be left alone, brought in line, refactored or rewritten. Returns a ranked report with the evidence and the cost, after fresh subagents have argued against every recommendation. Use when asked whether the code is consistent, which pattern to follow, what to refactor, where the tech debt is, "is this worth a rewrite?" or "why is this so hard to change?", and when a task keeps needing the same edit in several places or a workaround for the code around it. Reports only; it changes no code. For code nothing uses, use find-dead-code. For packages, use audit-dependencies. To plan a refactor it recommends, use write-plan.
---

# Audit patterns

Find where a codebase disagrees with itself, and where its design costs more than changing it would. Return a report that says what to do about each place and what shows it. Change no code.

Two things go wrong without a method. An agent copies whichever pattern it read first, so a third way appears beside the two that were there. And an agent asked for refactoring ideas always has some, because any code could be tidier. So every recommendation here names what the problem has already cost, and has to survive someone arguing for leaving it alone.

## Pick the size of the job

- **Asked for an audit**: run every step on the scope you were given. With no scope, cover the whole repository in step 1 and take the areas with the most evidence through the rest. Say in your result what you covered.
- **Noticed during another task**: don't stop to audit. Do steps 2 and 4 for the one job in front of you, follow the pattern you'd keep, and put a note in your result: where the ways differ, and which one you followed and why. If a refactor looks worth it, say so as a lead nobody has checked, not as a verdict. A verdict takes the full audit, with step 7.

Ask nothing at the start. Which pattern the team wants is a question only when the docs, the history and the code don't settle it. Put it in your result with your recommended answer.

## 1. Find where change is expensive

History shows where design hurts, and code that never changes costs nothing however it looks. Use a window long enough to hold a few months of normal work.

1. Files that change most often:

   ```bash
   git log --since='1 year ago' --no-merges --format= --name-only | grep -v '^$' | sort | uniq -c | sort -rn | head -40
   ```

   Drop lockfiles, generated files, translations and changelogs.
2. Files that attract fixes: the same command with `-i -E --grep='fix|bug|regress|revert|prevent|enforce|avoid|closes #'` added after `git log`. Read the history of the top files too, because many teams don't label fixes.
3. Files that change together without importing each other. Look through recent commits that touch the files above for the same group appearing again and again: one idea is spread over several places. A short script over `git log --name-only` counts the pairs.
4. What people have already said: `TODO`, `FIXME` and `HACK` comments, decision records, agent instructions that warn about an area, and issues or review comments about it.

For JavaScript and TypeScript, `npx -y fallow@latest health --hotspots --targets` ranks files by change and complexity, and `npx -y fallow@latest duplication --mode structural` finds copied code. Treat both as places to look, not as findings.

## 2. List the ways each job is done

1. List the jobs the code does over and over: reading and writing data, calling other services, validating input, checking permissions, handling and reporting errors, logging, configuration, dates and money, state in the interface, components for the same control, background work, naming and laying out files, setting up tests.
2. For each job in scope, find every way it's done, and search for each way by what it calls or imports. Count the call sites with a command, and keep the command. Open a few of each: two that look different can be the same, and two that share a name can behave differently.
3. For each way, find when it first appeared and whether recent commits still add to it:

   ```bash
   git log --reverse --format='%as %h %s' -S'<call or import>' -- <folder> | head -1
   git log --since='6 months ago' --format='%as %h %s' -S'<call or import>' -- <folder>
   ```

`-S` also lists commits that remove the text, so open a few to see which way they go.

Follow evidence that leads out of the scope far enough to judge the place in it, and say in your result where you went.

For a wide scope, split the jobs between subagents, and give each the scope and this step.

## 3. Find out why they differ

Before you call a difference a mistake, look for its reason in the commit that added it, the decision records and the comments beside it.

| What you find | What it means |
| :- | :- |
| A reason that still holds, such as a hot path that skips a helper | Not a finding. List it under "Differs on purpose". |
| A newer way that recent commits move towards, with old call sites left | An unfinished migration. The newer way is the one to keep. |
| Ways that grew apart with no reason recorded | Drift. Someone has to pick one. |
| A shared helper most callers work around | The helper is wrong, not the callers. |
| A written rule the code doesn't follow | One of them is out of date. Find which from recent commits. |

## 4. Pick the pattern to keep

Take the first of these that settles it: a written rule or decision that recent code follows, the way recent commits move towards, the way that handles cases the others get wrong, the way with the most call sites. The most common way isn't the right one when it's the one people are leaving.

Keep one of the ways that exists. Pulling identical copies into one helper counts as that. Recommend a new way only when each existing way fails at something you can name. Otherwise the codebase ends up with one more.

## 5. Give each place a verdict

| Verdict | When |
| :- | :- |
| Leave | It rarely changes, it differs on purpose, or bringing it in line costs more than the difference does. |
| Stop the spread | The old way does no harm where it is, but new code keeps copying it. Write the rule down or add a lint rule, and move old code only when it's being changed anyway. |
| Align | The ways are meant to do the same thing, and moving the call sites is mechanical. Say so first when one of the ways is broken. |
| Refactor | The structure causes repeated edits or bugs, and it can be changed in steps that each keep the tests passing. |
| Rewrite | The part's basic assumption is wrong for what it has to do, and no series of steps gets out of it. |

Refactor and Rewrite need a cost already paid: bugs traced to the design, commits that made the same edit in several places, work that was dropped or worked around. "Hard to read" and "old" aren't costs. With no cost to point to, the verdict is Leave, Stop the spread, or an Align that touches a handful of files.

Rewrite needs all of these as well. When one is missing, the verdict is Refactor, starting with the step that would supply it:

- You can say which assumption is wrong and show the code fighting it.
- The part has an edge you can draw, with a list of what calls it.
- What it does today is pinned down by tests, or can be before the work starts. That includes the odd behaviour people rely on.
- The new part can run beside the old one, take over a piece at a time, and be turned back.
- You can say why a refactor in steps doesn't get there.

## 6. Rank them

Order by what the problem costs each time someone works there, times how often that is, against the work and risk of changing it. An ugly file nobody has touched in two years goes last or nowhere. Keep at most ten, because a list of forty gets none of them done.

## 7. Have the recommendations attacked

You found these, so you're the wrong one to judge them.

1. Start fresh subagents as defenders of the code as it is, one for every few recommendations. Give each the recommendations with their evidence, the repository, and this job: for each one, find the reason the difference exists, a case where the ways behave differently so that moving call sites would change behaviour, evidence that it costs nothing, or a smaller change that gets most of the benefit.
2. For a Rewrite, run the `challenge` skill on it instead, and send the Heir and the Builder as the picked personas. Being wrong about a rewrite costs months, so it earns the larger attack.
3. Open the code behind each objection before you accept it. Then drop, downgrade or shrink what didn't survive. One that shrank stays in the list as what's left of it, and one that fell goes under "Leave alone" with the reason.

If you can't start subagents, argue each case yourself after a fresh read of the code, and say in your result that it wasn't independent.

## Your result

```markdown
Scope: <what was covered, the history window, and what wasn't covered>
In short: <two or three sentences: how consistent the code is, and the one thing most worth doing>

## Recommendations

1. <Verdict>: <the job or area, and what's wrong with it>
   Where: <each way, its call sites, when it appeared, and whether it's still being added>
   Cost so far: <bugs, repeated edits or workarounds, with commits or issues, or "none yet">
   Keep: <the pattern to follow, with one file that shows it done well>
   Change: <what moves, roughly how many files, and the first step that's worth doing by itself>
   Risk: <what could break, and what would catch it>
   Argued against: <the strongest case for leaving it, and why it lost>

## Rules worth writing down

- <one line for the agent instructions or a lint rule that stops the spread>

## Leave alone

- <place>: <why it isn't worth changing>

## Differs on purpose

- <place>: <the reason, and where it's recorded>

## Open questions

1. <Which way the team wants, when nothing settles it.> Recommended: <answer>.

Not checked: <areas, history or services you couldn't read>
```

Leave out empty sections. "The code is consistent where it matters" is a good result. Read [EXAMPLES.md](EXAMPLES.md) before your first audit in a session.
