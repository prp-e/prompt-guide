# Decide whether to divide the work

## Explain the roles

A coordinator gives out jobs and checks that the pieces fit together.
A subagent is a separate helper responsible for a smaller part of the task.
Parallel work means two helpers can make progress at the same time.
A request to write a prompt about helpers is separate from permission to start them.

## Choose a workflow

Use one worker when the next decision depends on the previous result or the task is too small to justify coordination.
For independent reviews, give both reviewers the same unchanged version and a different question.
For changes that touch the same file, assign one editor and let the others report findings.
When two people need the same decision, settle it before they start.
For separate components, agree on what each will send or receive and who will run the combined result.
If parallel execution is unavailable, perform the reviews in sequence and disclose the actual method.

## Example — two reviewers and one map

> For this session, interpret “swarm” as a request for up to two independent reviews when supported and authorized.
> Give both reviewers the same saved version of the map.
> Ask one to locate blocked routes and the other to check whether signs can be read from each junction.
> Ask each reviewer for a location, a way to repeat the issue and a visible observation.
> Keep both reviews read-only and have one coordinator combine duplicates.
> Stop after the combined report so I can choose the next change.

The two reports may describe one obstacle from different perspectives.
For example, a player who cannot see the sign might describe an open path as a dead end.
Test the route separately from the sign before choosing which part to change.

## Cost exercise

Suppose route review takes six minutes and sign review takes four minutes.
One worker would take ten minutes if the tasks are performed consecutively.
Two simultaneous reviewers would finish the longer branch in six minutes under ideal conditions.
Adding two minutes for coordination gives eight minutes of elapsed time.
A shorter wait can still use more total computation.
If the helper budget is unknown, propose a bounded trial and avoid changing persistent settings.
A request for maximum effort becomes more useful when translated into a quality target and a stopping point.

## Handoff after a change of assistant

> Continue from the tested version where both bridges work and only the return sign is hard to read.
> Leave movement speed and bridge positions unchanged.
> Rotate the existing sign toward the tower exit and capture that view before and after the change.
> Report whether the reverse approach became harder to read.

Include the version identifier when one exists and avoid inventing one when it does not.
