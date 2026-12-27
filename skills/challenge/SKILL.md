---
name: challenge
description: Attack an idea, plan, design, decision, document or proposal with fresh subagents in personas picked to disagree with it in different ways, have others try to knock each objection down, and return only the objections that survive, with a stronger version. Use when asked to challenge, critique, red-team or poke holes in something, to play devil's advocate, to review a plan or a design, for "is this overkill?", "what am I missing?" or "is there a better way?", and before settling on a choice that would be hard to undo. Starts several subagents and changes no files. For a code change use review-change. To be asked questions about an idea instead, use grill.
---

# Challenge

Take something someone means to act on, have it attacked by people who each want something different from it, and return what survived: a verdict, the objections that hold, and a stronger version. You coordinate. Fresh subagents attack, and other fresh subagents defend. Edit no files: whoever asked decides what to change.

An agent that helped shape an idea agrees with it, and one asked to find problems always finds some. The first is why the attackers get none of the conversation. The second is why every objection has to survive a defender before it's reported.

## 1. Pin down what is being challenged

1. Write the brief: what is proposed, the problem it solves, the requirements as they were stated, and what is already settled. Copy the author's own words where you can. For a file, give its path. If the problem isn't stated, infer it and mark it "Assumed".
2. Leave out your own view, the reasons you'd give for the proposal, and who wrote it. A reason the proposal itself states stays, because an attacker has to answer it.
3. List what the author has settled: their recorded answers, a decision log, a decision record. Those are reopened only with a fact the author didn't have.

Ask only when you can't tell what is being challenged. If there's nothing to challenge, say so and stop.

## 2. Pick the personas and send them

Send these three, and one to three more from [PERSONAS.md](PERSONAS.md) that fit the subject:

| Persona | Gets | Asks |
| :- | :- | :- |
| Skeptic | The brief | Is the problem real, and does this solve it? |
| Minimalist | The brief | What's the smallest version that solves it? |
| Rival | Only the problem, the requirements and what's settled, without the proposal | What would I do instead? |

The Rival never sees the proposal. An agent that reads one first returns a variation of it.

For something small or easy to undo, send two: one as the Skeptic and the Minimalist, and one as the Rival.

Start them in parallel with the briefs in [PERSONAS.md](PERSONAS.md). If the host can't start subagents, play each persona yourself, the Rival first, and say in your result that the challenge wasn't independent.

When the proposal is a plan for a software change, also read [PLANS.md](PLANS.md).

## 3. Have the objections attacked

1. Where several personas raise the same objection, keep it once, in the clearest one's words, and note everyone who raised it.
2. Compare the Rival's answer with the proposal. Where the Rival's meets a requirement better, or meets them all for less, write that up as one objection and quote the Rival's answer in it. Different isn't better.
3. Start one new defender subagent per persona that has objections, with the defender brief in [PERSONAS.md](PERSONAS.md). The Minimalist's cuts go with its objections. Apart from the Rival's, send each objection exactly as it was written, with nothing of your own.
4. Keep an objection the defender marks Stands, or Partly with what's left of it. When the defender keeps the problem but rejects the change, use the defender's change if it gives one, or a smaller one of your own. List the ones that Fall with the reason, so a wrong rejection can be caught.
5. Check the evidence behind each objection you keep: open the file, the source or the number it cites.

## 4. Build the stronger version

1. Apply the surviving objections to the proposal, each with the smallest change that answers it. The result is usually shorter. If it grew, check each addition against an objection.
2. When no change to the proposal can answer an objection, the verdict is Rethink, and the stronger version is the approach that does, often the Rival's.
3. If the stronger version takes a different approach, attack it once: one fresh Skeptic and one defender. Don't go a third round. Each round finds something, and the last ones find things that don't matter.

## Rules for every objection

- Tie it to the stated problem and a named part of the proposal, or leave it out.
- When the proposal gives a reason for something, answer that reason. If it holds, the part stays.
- Requirements are what was asked. A broader reading is a question for the author, not a gap in the proposal.
- Say what to cut or change. Don't write "consider" or "you might want to".
- Don't make the proposal bigger. When the real fix is bigger, such as a design that makes every change like this hard, put it under "Wider change" with what it would simplify and what it costs.
- Don't swap in a tool you prefer when the proposal's choice works.
- "No objections" is a good result.

## Your result

```markdown
## Challenge: <what it proposes>

<Verdict>: <one sentence on why.>

Attacked by: <the personas, and for the picked ones why they fit>. <"Not independent" if you played them yourself.>

### Problem

<One sentence, then the stated requirements. Start with "Assumed:" if inferred.>

### Objections that stand

1. <What's wrong, and with which part.> Raised by: <personas>.
   Evidence: <what shows it>. <For Partly, what the defender knocked down.>
   Change: <the smallest change that answers it>.

### Stronger version

<The proposal with the changes made: a short numbered list, or two to four sentences.>

### Cuts

| Part | Why it goes | Add it back when |
| :- | :- | :- |

### Decisions

| Decision | Why it matters | Options and cost | Pick |
| :- | :- | :- | :- |

### Wider change

<What in the current design makes this hard, the change that would fix it, what it would simplify and what it costs.>

### Open questions

1. <Question only the author can answer.> Recommended: <answer, worded so "yes" accepts it>.

### Fell

- <objection>: <why the defender rejected it>.

### Not checked

<What nobody could verify, and what was assumed instead.>
```

| Verdict | Use it when |
| :- | :- |
| Holds | No objection stands that would change what someone does. |
| Strengthen | It solves the problem, and the surviving objections make it better or smaller. |
| Rethink | It solves a different problem, something already solves it, or a different approach is clearly better. |

A decision belongs in the table when it changes an interface someone else uses, stored data or behaviour people notice, or is hard to undo. The rest are the author's to pick.

Put each point in one section. An objection whose answer is a choice goes under Decisions, and a decision with a clear pick isn't also an open question. Leave out empty sections, use the proposal's own names for its parts, and keep each objection to a few lines. When the proposal holds, leave out the objections and the stronger version, and keep "Fell" and anything else that has content. No praise and no closing summary. Read [EXAMPLES.md](EXAMPLES.md) before your first challenge in a session.
