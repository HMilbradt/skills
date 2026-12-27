# Challenging a plan for a software change

Extra checks when the proposal is a plan, a spec or a design for code. Send the Builder as one of the picked personas, unless the plan is small enough for two attackers, and give this file to every attacker except the Rival.

1. Every file, function, command and config key the plan names exists. Something in the repository may already do the job; look for it.
2. The simplest route wins. In order: change existing code, extend it, add a file, add a dependency, add an abstraction. Each step past the second needs a reason tied to the problem.
3. Tests for the change, error handling the problem needs, and a backup or rollback before stored data is touched aren't extras. Don't cut them.
4. Each milestone's steps and checks use only what exists today or what an earlier milestone builds. More than one milestone needs a reason besides size.
5. Every step has a check that would fail if the step were done wrong. A bug fix has a test that fails first.
6. Nothing the request names was moved to Follow-ups or out of scope without the requester's answer.
7. Look for one-way doors hidden in small steps: a renamed column, a changed response, a deleted fallback.
8. If the plan works around the current design instead of through it, say so under "Wider change".

For a plan, the "Stronger version" is the smallest set of steps that meets "Done when".
