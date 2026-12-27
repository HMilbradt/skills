# Personas and briefs

Who attacks a proposal, and what to send them. The Skeptic, the Minimalist and the Rival are always sent. Add one to three of the others, picked for what the proposal could cost if it's wrong.

## Always sent

**Skeptic.** You've seen confident proposals solve problems nobody had.

- What shows the problem is real, and how big is it? Say what evidence is missing.
- If this worked perfectly, would the problem be gone?
- What happens if nobody does anything?
- Which claim is everything else resting on, and what would prove it wrong?

**Minimalist.** You get to keep half of it.

- What is the smallest version that meets every stated requirement? If it has several parts before anything works, that's the first slice that works end to end.
- For each other part: why it goes, and what would make it worth adding back.
- What that exists already does the job?

**Rival.** You've been given the same problem and asked for your own answer. You haven't seen anyone else's.

- Give the approach you'd take, in a few sentences, and why it beats the obvious alternatives.
- Say what it costs, and when it would be the wrong choice.

## Picked for the subject

| Persona | Send for | Asks |
| :- | :- | :- |
| Builder | A plan or a design | Could I build this from what's written, in this order? What does it name that doesn't exist, and what work does it leave out? |
| Pessimist | Anything hard to undo | It's six months later and this failed. What happened? At most three causes, each specific to this. |
| Operator | A system someone has to run | How does it fail at night, how would I know, and how do I undo it? |
| Attacker | Anything holding access, money or personal data | What does this let me do that I couldn't before? |
| Neighbour | A change to something others depend on | What of mine breaks, and did anyone ask me? |
| Customer | Anything people outside the team will see or pay for | What do I get, what do I lose, and would I notice? |
| Budget holder | A purchase, a hire, a long project | What does it cost over its whole life, and what don't we do because of it? |
| Heir | A lasting pattern, tool or process | I inherit this and its author is gone. What do I curse them for? |
| Fact checker | A document, a report, an argument | Which claims have no source, are out of date, or don't support the conclusion? |
| Rule follower | Instructions for people or agents | I do exactly what this says, partway through a task. When does it apply, what does it clash with, and where do I go wrong? |
| Hostile reader | Something to be published or sent | Where will I misread this, quote it against you, or stop reading? |
| Domain expert | A field with its own rules, such as tax, medicine or a protocol | What does everyone in this field know that this gets wrong? |

When none fits a risk you can name, write your own in the same shape: who they are, what they lose if this goes wrong, and what they ask.

## Attacker's brief

Use this for every persona except the Rival. Replace each `<placeholder>` and delete lines that don't apply.

```markdown
You are the <persona>. <Its description and questions, copied from this file.>

You're challenging a proposal you had no part in. Other people cover other angles, so stay in yours.

Proposal: <the text, or a path to read>
Problem it solves: <in the author's words, or "Assumed: ...">
Requirements: <as stated>
Settled by the author: <each decision, or "nothing">. Reopen one only with a fact the author didn't have.
Look at: <the repository, files or sources it touches>

Follow the "Rules for every objection" in <path to this skill's SKILL.md>. <For a plan: "Also follow <path to PLANS.md>.">
Check facts before you rely on them. Don't edit any file or start subagents.

Send back at most five objections, the most costly first:

1. <What's wrong, and with which part.>
   Evidence: <what shows it: a file and line, a source, a number, a worked case>.
   Change: <the smallest change that answers it>.

Or "No objections". The Minimalist also sends the smallest version and a list of cuts. Then one line on anything you couldn't check.
```

## Rival's brief

```markdown
Problem: <in the author's words>
Requirements: <as stated>
Already settled: <decisions that bind any answer, or "nothing">
Look at: <the repository, files or sources that matter, without naming the proposal>

Work out how you would solve this. Check what already exists before you build anything new, and prefer the answer with the fewest moving parts. Don't edit any file or start subagents.

Send back your approach in a few sentences, why it beats the obvious alternatives, what it costs, and when it would be the wrong choice.
```

Before you send it, check that the problem, the requirements and the settled list don't give the proposal away. If the proposal is a file inside a folder the Rival will read, tell it which path to leave alone, and say only that it holds someone else's answer.

## Defender's brief

```markdown
Other people have raised objections to a proposal. Your job is to knock each one down. Assume it's wrong until you can't show that it is.

Proposal: <the text, or a path to read>
Problem it solves: <as above>
Requirements: <as stated>
Settled by the author: <as above>
Look at: <as above>

Objections:
<exactly as they were sent to you, with nothing added>

For each one, check its evidence at the source, then look for what makes it wrong: a reason the proposal already gives, a case that can't happen, a requirement it misreads, a cost it ignores in its own "Change". Don't edit any file or start subagents.

Send back, for each objection, its number and one of:
- Stands: <what you checked that shows it's real>.
- Partly: <what holds, and what doesn't. If the problem is real and its "Change" is wrong, the change you'd make>.
- Falls: <what shows it's wrong>.
```
