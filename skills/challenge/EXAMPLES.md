# Good and bad challenges

Each example shows a proposal, a challenge that went badly, and one that went well. Proposals, names and systems are invented.

## A plan that builds a framework for one caller

The plan:

```markdown
## Reliable webhook delivery

Problem: webhooks to the billing partner fail during short 503 outages, and we drop them.

1. Add a `RetryPolicy` interface with `ExponentialBackoff`, `LinearBackoff` and `FixedDelay` implementations.
2. Add a strategy registry so other teams can register their own policies.
3. Add config keys `webhooks.retry.strategy`, `webhooks.retry.max_attempts` and `webhooks.retry.base_delay_ms`, with per-endpoint overrides.
4. Wrap the webhook sender in the configured policy.
5. Add tests for each strategy.
```

Bad: praises the plan as extensible, then suggests adding a circuit breaker and a dead-letter queue. The plan was already bigger than the problem, and the challenge made it bigger again.

Good:

```markdown
## Challenge: retry failed webhooks

Strengthen: the problem needs one retry loop, and the plan builds a framework around it.

Attacked by: Skeptic, Minimalist, Rival, Builder (it's a plan) and Neighbour (the partner receives what changes).

### Problem

Webhooks to the billing partner fail during short 503 outages and are dropped. Stated requirement: deliver them once the partner recovers.

### Objections that stand

1. The plan never says what happens when the last attempt fails, so a long outage still drops webhooks without a trace. Raised by: Skeptic, Builder.
   Evidence: `send` in `webhooks/send.go` returns the error, and its one caller ignores it.
   Change: log the event ID when the last attempt fails.

### Stronger version

1. In the existing webhook sender, retry on 5xx responses and timeouts with exponential backoff and jitter. Set the attempt limit as a constant.
2. When the last attempt fails, log the event ID so a dropped webhook can be found.
3. Add two tests: one where the partner fails twice and then succeeds, and one where every attempt fails.

### Cuts

| Part | Why it goes | Add it back when |
| :- | :- | :- |
| `RetryPolicy` interface and its three strategies | One sender uses one strategy. | A second sender needs a different policy. |
| Strategy registry | No other team has asked to register a policy. | Another team asks. |
| Config keys and per-endpoint overrides | Nobody has asked to tune retries, and a constant changes in a one-line commit. | Operators need to change retries without a deploy. |
| Tests for each strategy | They test code that is cut. The two retry tests replace them. | The strategies come back. |

### Decisions

| Decision | Why it matters | Options and cost | Pick |
| :- | :- | :- | :- |
| Retries can deliver the same webhook twice (Neighbour) | A timeout doesn't say whether the partner processed the request, so they'd see duplicates | Rely on the event ID every webhook already carries (no cost if the partner deduplicates); add an idempotency header (needs the partner's support); never retry some event types (those stay dropped) | Event ID |

### Fell

- "Use a message queue instead of retrying in the process" (Rival): the defender showed the longest outage was four minutes, which a retry loop covers. A queue is a new service to run.

### Not checked

Whether the partner's docs say they deduplicate by event ID. Not read.
```

The good one keeps the tests, because they prove the retry works. It cuts the tests only for code that no longer exists. The queue is listed with the reason it fell, so an author who expects longer outages can disagree.

## A padded challenge and a sharp one

The plan:

```markdown
## Monthly orders export

Problem: finance needs last month's orders as a CSV for their monthly reconciliation.

1. Add an "Export orders" button with a month picker to the existing admin orders page.
2. The button calls a new endpoint that runs the existing orders query for that month and streams the rows as CSV.
3. Columns: order ID, date, customer ID, total, tax, status.
```

Bad:

```markdown
Overall this is a solid plan! A few things to consider:

- Consider moving the export to a background job queue in case it grows.
- You might want to support Excel and JSON as well.
- Consider a scheduled email so finance gets the file automatically.
- Think about security.
- It may be worth building a dedicated reporting service instead.
- Make sure to add monitoring and alerting.
```

Every item starts with "consider" or its cousins, so the author can't tell which ones matter. Most would make the plan bigger, and none is tied to the problem. The one thing that does matter, the column set, is missing.

Good:

```markdown
## Challenge: monthly orders export

Holds: it extends the existing admin page and query and adds one endpoint.

Attacked by: Skeptic, Minimalist, Rival, Builder (it's a plan) and Customer (finance uses the file).

### Decisions

| Decision | Why it matters | Options and cost | Pick |
| :- | :- | :- | :- |
| The CSV columns | Finance's spreadsheets will depend on them | Agree the columns with finance before shipping (one conversation); ship and change them later (breaks their formulas) | Agree first |

### Not checked

How many orders a month holds. If one month can't stream within the request timeout, a background job becomes part of the plan.
```

Instead of "consider a background job", the good one names the fact that would make one necessary.

## A one-way door hidden in a small plan

The plan speeds up the dashboard by caching each user's stats. Its last step reads: "While we're in there, rename `users.last_login` to `users.last_seen_at`, since the name is misleading."

Bad: agrees the new name is clearer and moves on.

Good: cuts the rename, because it changes stored data.

```markdown
### Cuts

| Part | Why it goes | Add it back when |
| :- | :- | :- |
| Rename `users.last_login` | The dashboard speed problem doesn't need it, and renaming a column changes stored data that other code and reports read. | It's its own change, with a list of what reads the column and a migration. |
```

## A rethink

The plan adds a nightly cron job and a script that truncates container log files once they pass a size limit.

Bad: suggests better error handling in the script and a test for the size check. It polishes a script that shouldn't exist.

Good:

```markdown
## Challenge: cap container log size

Rethink: the container runtime's log driver already rotates logs by size, so no script is needed.

Attacked by: Skeptic, Minimalist, Rival, Builder (it's a plan) and Operator (someone has to run it).

### Stronger version

1. Set the log driver's maximum size and file count in the existing daemon config.
2. Restart the daemon, then recreate the containers. Existing containers keep their old log settings until they are recreated.

### Decisions

| Decision | Why it matters | Options and cost | Pick |
| :- | :- | :- | :- |
| Recreating the containers | Each service stops briefly | Recreate all of them in a quiet window (short outage per service); recreate only those with large logs (the rest stay uncapped until their next recreate) | Quiet window |
```

The Rival found this one. It was given only "container logs fill the disk" and came back with the log driver. The attackers who read the plan first all argued about the script.

## An idea that isn't code

The proposal: "Move the weekly customer newsletter to daily, because more email means more visits."

Bad: a list of email best practices, with a suggestion to personalise the content.

Good:

```markdown
## Challenge: send the newsletter daily

Rethink: visits come from one kind of issue, so sending more of the others won't add them.

Attacked by: Skeptic, Minimalist, Rival, Customer (they receive it) and Budget holder (someone writes it every day).

### Problem

Visits from the newsletter are flat. Stated requirement: more visits, with the same team.

### Objections that stand

1. The number of issues isn't what drives visits. Raised by: Skeptic.
   Evidence: in the send report, the four product-news issues brought 71% of the quarter's visits, and the nine others 29%.
   Change: test the claim before building a daily process on it.
2. Daily doesn't fit "the same team". Raised by: Budget holder.
   Evidence: one issue takes a day and a half to write, by the team's own estimate in the proposal.
   Change: none within the proposal.

### Stronger version

Stay weekly. Lead every issue with product news for six weeks, and compare visits with the last six.

### Fell

- "Daily email will double unsubscribes" (Customer): the defender found no figure behind it, for this list or any other.
```

The unsubscribe objection sounds right and agrees with the verdict. It still falls, because nothing supports it.
