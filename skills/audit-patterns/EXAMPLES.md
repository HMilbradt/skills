# Good and bad recommendations

Each example shows what the code looks like, a recommendation that went badly, and one that went well, followed by what changed. Names and systems are invented.

## An unfinished migration

Data is fetched with `useEffect` and `fetch` in 61 components, and with `useQuery` in 23.

Bad: "Align: most components use `useEffect`, so convert the 23 `useQuery` ones for consistency."

Good:

```markdown
1. Stop the spread, then Align: components fetch data in two ways
   Where: `useEffect` with `fetch`, 61 components, none added in six months. `useQuery`, 23 components, first in the pull request "Move data loading to useQuery", and in every new screen since.
   Cost so far: four fixes for stale data after a save, all in `useEffect` components (a1b2c3d, d4e5f6a, b7c8d9e, f0a1b2c).
   Keep: `useQuery`, as in `orders/OrderList.tsx`.
   Change: add the rule now. Move the nine components that load data the user can edit, because all four bugs were there. The other 52 can move when they're next changed.
   Risk: a component that relies on fetching again on every visit. The existing screen tests cover seven of the nine.
   Argued against: the other 52 work and rarely change. That case won, so they stay.
```

What changed: the bad one counted call sites and missed the direction. The good one reads the history, ties the work to bugs that happened, and moves nine components instead of 61.

## A difference with a reason

Every endpoint validates input through `parseBody`, except `ingest/events`, which reads fields by hand.

Bad: "Align: `ingest/events` skips the shared validator."

Good: a line under "Differs on purpose": "`ingest/events` validates by hand. The commit that added it measured `parseBody` at a third of the request time on this route."

What changed: the good one looked up the commit before calling it a mistake.

## A rewrite nobody needs

`legacy/invoice-pdf.js` is 1,900 lines, has no types and builds PDFs with string offsets. It was last changed two years ago.

Bad: "Rewrite: this file is unmaintainable and should be replaced with a modern PDF library."

Good: a line under "Leave alone": "`legacy/invoice-pdf.js`: hard to read, but no change and no bug in two years. Look again when the invoice layout has to change."

What changed: the bad one judged the look of the code. Nobody pays for that file until someone has to change it.

## A rewrite that earns it

Bad: "Rewrite: the permissions module is messy and has caused bugs. Rebuild it with a cleaner architecture."

Good:

```markdown
1. Rewrite: the permissions check assumes a user belongs to one team
   Where: `auth/can.ts` reads `user.teamId`. 14 callers pass a made-up user with another `teamId` to check a second team.
   Cost so far: three access bugs in a year, each from a caller that forgot the made-up user (issues 212, 260, 301). Guest access was dropped because of it.
   Keep: nothing that exists. Each caller works around the same assumption.
   Change: a check that takes the user and the team, 38 call sites. First step: write today's answers for every role and action as a table of tests.
   Risk: someone gains or loses access. Run both checks for a week, log where they disagree, and switch one route group at a time.
   Argued against: add an optional team argument to `can`. It lost because the role is stored on the user, so the answer would still be wrong for the second team.
```

What changed: the good one names the assumption, shows the code fighting it, lists what it cost, and has a way to run old and new side by side. It says why the smaller refactor doesn't get there.

## A note during another task

The task is to add a field to the customer form. Its two nearest neighbours validate differently.

Bad: spends the session comparing every form in the application, or copies the nearest form and says nothing.

Good: adds the field, and ends its result with: "Forms here validate in two ways: a schema (12 forms, every one added this year) and checks inside the submit handler (5, all older). I followed the schema. The five aren't worth a change of their own, and a line in AGENTS.md would stop new ones."
