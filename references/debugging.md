# When the result looks right but behaves wrong

## Reconstruct the failure

Start with the last point where the learner saw the expected behavior.
Capture the initial state, the smallest repeatable action, the actual outcome and the expected outcome.
Ask for the exact visible error when it would change the diagnosis.
If the learner cannot locate a technical log, start with what the screen shows.
Use a harmless test item and avoid asking for passwords, tokens or personal records.

### A message a beginner can send

> I opened the list, added Pears and saw one new row.
> After I refreshed the same page the row disappeared.
> Check whether the app saved the item and whether it reads saved items when it opens.
> Keep the existing layout and do not clear my saved data.
> After the fix, refresh twice and confirm there is exactly one copy.

If the saved record exists but the row is missing, investigate how the display is rebuilt.
If the record was never stored, investigate the save step.
If storage is unavailable, explain that limitation before proposing a different storage system.

## Worked example — chips and a misleading win

Use a practice game with fictional chips and an ordinary one-to-one payout.
Begin each test with 100 chips and set aside 10 for one hand.
The balance immediately after setting the stake aside is 90.
On an ordinary win the game returns 20 including the original stake, leaving 110 and a net gain of 10.
On a loss the balance stays at 90 and the net loss is 10.
On a tie the stake comes back, leaving 100 and a net change of zero.
These examples exclude special payouts, splits and doubled stakes.

> Reproduce an ordinary win, a loss and a tie from separate starting balances of 100 play chips with a stake of 10.
> Compare each final balance with the net change shown to the player.
> If the balance is 110 and the message says a profit of 20, inspect which value the message uses before changing the payout.
> Fix only the layer responsible and repeat all three hands.
> Show expected and observed values separately and identify any hand you could not reproduce.

A matching balance does not prove that the calculation of profit is correct.
Check the recorded change and the displayed message independently.
A regression check repeats something that worked before to see whether a new change broke it.

## Recover without losing work

If a change made things worse, stop adding features and identify the last working version.
Explain Git as a tool that records named checkpoints of files and GitHub as a place where a project can be hosted.
Saving a checkpoint locally and publishing it are separate actions.
Before suggesting a rollback, distinguish the assistant's edits from unrelated work the user wants to keep.
Prefer a narrow reversible fix and describe the scope of any proposed restoration.
Do not treat a casual request to “do the Git thing” as permission to discard changes or publish a repository.

## Handoff for a non-programmer

Report what changed in terms of visible behavior.
Give the exact starting screen, action and expected result of the shortest useful test.
Separate checks actually run from checks still waiting for the user's environment.
If the issue remains, provide a follow-up message containing the strongest observation and one unresolved question.
