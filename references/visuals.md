# Show the behavior

## Match the evidence to the problem

Use a screenshot for layout, a short recording for timing and a sequence of actions for a bug that depends on prior state.
Label the current behavior and the desired reference separately.
Ask the user to crop private notifications, account details and irrelevant faces before sharing a recording.
If a referenced attachment is missing, offer a draft based on the description and name the detail that still needs the file.
Never invent observations about unseen frames.

## Example — a sliding panel

A still image of the final resting position will hide an overshoot.
Ask for the instant before opening, the farthest point of travel and the final position.
Use timestamps only if the user provided them or identify them as an example.

> In my current recording the panel passes its destination at 0.8 seconds and snaps back at 1 second.
> Keep its width, final position and total opening time unchanged.
> Make the panel approach the final edge without passing it.
> Open it, close it and open it again to check that the second run starts cleanly.

If only images are supported, number the frames and annotate which way the edge moved between them.
A static mockup is still useful for specifying the destination.

## Example — a roll triggered by a key

A motion reference describes the path while the control instruction defines when it occurs.
Identify the starting stance, the lowest shoulder position and the return to standing.
Specify which details to ignore so that clothing or background does not become an accidental requirement.

> Borrow the shoulder path and recovery timing from my motion reference.
> A new press of Shift should trigger one roll in the current movement direction.
> Holding Shift should not trigger another roll.
> Restore normal movement after recovery and keep the existing character design.

### Test sequence

- Tap once and expect one complete roll.
- Hold through two possible roll durations and expect one roll in total.
- Release and press again after recovery and expect a second roll.
- Walk immediately afterward and verify that the character responds.

## Example — an impact sound

Record the event that the sound accompanies and the event that follows it.
Ask for numbered alternatives with comparable perceived loudness before integrating any one of them.

> Let me hear three wooden shield impacts against the same footsteps.
> Give the first a dry knock, the second a hollow body and the third a heavier low end.
> Keep the beginning of option two and shorten its tail until the next footstep is audible.

If sound generation is unavailable, return a description for a sound designer and a listening test.
