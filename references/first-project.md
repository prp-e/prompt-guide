# The first ten minutes

## Explain what the learner is doing

Vibe coding means describing software in everyday language, letting a coding assistant make a version and trying it yourself to decide what should change.
A prompt is the message you give that assistant.
An agent is an assistant that can take actions through available tools, such as editing a file or opening a preview.
A preview is a working view where you can click things before sharing the project.
Explain only the terms needed for the next action.

## Find a starting point

If the user says they have no idea where to begin, ask what they would click first if the finished product were already open.
If they struggle to answer, offer a choice drawn from their idea, such as saving a recipe or finding one already saved.
For an existing project, ask the receiving assistant to inspect the relevant screen and preserve existing behavior before choosing a new framework.
For a first experiment without a project, suggest a disposable local preview using invented data.
If the user is in a chat that only returns text, ask for a self-contained HTML file and explain how to open it.
If they already have a project preview, give steps for that preview rather than adding a second setup path.

## Worked example — a first reading list

A beginner wants an app that remembers books, lets friends vote and recommends what to read.
The smallest useful question is whether they can record and retrieve a title.
Explain that sharing and recommendations belong to later rounds because they depend on having a list to work with.

> Make a personal reading list I can try in a browser on this device.
> Give me a title field, an Add button and a list below it.
> When I enter The Little Prince and press Add, show the title exactly once and clear the field.
> Ignore an empty title and tell me what to type.
> Keep the list after I refresh in this browser.
> Leave accounts, recommendations and sharing for a later round.
> Tell me how to open the result and which checks you ran.

### First run

1. Paste the block into the coding assistant with your intended project open.
2. Open the preview it gives you and add the sample title.
3. Refresh the same preview and count the copies you see.
4. Press Add again with an empty field and check that the list stays unchanged.

If the title disappears, report that it appeared before refresh and disappeared afterward.
A title that never appeared needs a different investigation from one that vanished after refresh.
Storage in one browser does not promise syncing across devices.

### Follow-up after a successful run

> Add a way to mark one book as finished without deleting it.
> Keep my existing titles and preserve the finished state after refresh.
> Add two different titles, finish the second one and verify that the first stays unfinished.

## Another walkthrough — the island

The original lesson follows a player leaving a house, crossing a bridge and returning without directions.
A picture can prove that a bridge exists while leaving its walkability unknown.
A developer who memorized the route can prove traversal while leaving wayfinding unknown.

> Build a rough playable map with a house, a tower and two distinct crossings.
> Start me at the house and let me walk to the tower by one route and return by the other.
> Use clear landmarks and postpone detailed buildings and combat.
> Test both crossings in both directions and record where movement stops unexpectedly.
> Give a first-time player only the destination and note where they ask for help.

If a fresh player is unavailable, mark navigation by a newcomer as untested.
