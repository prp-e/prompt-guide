# Prompt Guide

**Turn a rough idea into a coding prompt you can actually test.**

You can start with something as simple as “I want a website that remembers my favorite songs” and leave with a first request, a way to try it and a next step if it breaks.

## Start here if you have never written code

Vibe coding is building software by explaining what you want to an AI assistant, trying the result and asking for changes.
A prompt is just the message you send.
Prompt Guide is a skill, which means it gives your assistant a reusable way to coach you.

You can try the [first project](references/first-project.md) in any coding chat by copying its reading-list example.
You can also install the skill in Codex to get help with your own idea.

## Install in Codex

### Without a terminal

Open a Codex conversation and send the following request.

> Use `$skill-installer` to install the skill at the root of https://github.com/prp-e/prompt-guide under the name `prompt-guide`.

Start a new conversation and type `$prompt-guide` to select the skill.

If it does not appear, restart Codex and check the [official skills documentation](https://learn.chatgpt.com/docs/build-skills).

### With Git

If you use macOS or Linux and have Git installed, run these commands in a terminal.

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/prp-e/prompt-guide.git "$HOME/.agents/skills/prompt-guide"
```

Choose one installation method to avoid duplicate entries.
The skill itself needs no extra packages or API keys.

## Your first conversation

**You**

> $prompt-guide I have never coded and want a page where I can save my favorite songs.

**A possible prompt to paste into your coding assistant**

> Make a page I can open in my browser to save song titles.
> Give me a title box, a Save button and a list.
> When I save Night Walk, show it once and clear the box.
> Keep the list when I refresh the page in this browser.
> Leave streaming, accounts and cover art for later.
> Tell me how to open the result and which checks you ran.

**Try it yourself**

1. Open the preview and save a song called Night Walk.
2. Refresh the same page twice.
3. Check that the song is still there exactly once.

**If the list goes blank**

> $prompt-guide My song appeared after saving but vanished when I refreshed the page.

This observation gives the assistant a useful clue about when the problem happens.

## Choose how much help you want

- `$prompt-guide` Give me only a prompt for a timer that pauses when I click it.
- `$prompt-guide` Teach me how to turn my rough game idea into a first playable test.
- `$prompt-guide` Review my request to make the screen feel less crowded.
- `$prompt-guide` Help me explain a bug using three screenshots.
- `$prompt-guide` Decide whether splitting this task between assistants will save time.
- `$prompt-guide` Write a prompt and then implement it in the current project.

## نمونهٔ فارسی

> $prompt-guide می‌خواهم یک دفترچهٔ ساده برای ثبت خرج‌هایم بسازم و برنامه‌نویسی بلد نیستم.

راهنما می‌تواند از ثبت یک هزینه شروع کند و به شما نشان دهد چطور بعد از باز کردن دوبارهٔ صفحه، باقی ماندن آن را بررسی کنید.

## Read the lessons

1. [Your first project](references/first-project.md) takes a large idea down to one working interaction.
2. [Spoken corrections](references/corrections.md) explains how to change your mind without losing the useful parts.
3. [Visual references](references/visuals.md) shows how to describe movement, sound and the timing of a bug.
4. [Teamwork](references/teamwork.md) explains when several assistants help and when one is faster.
5. [Feedback](references/feedback.md) turns subjective reactions and ambitious goals into fair comparisons.
6. [Debugging](references/debugging.md) follows a mistake from the visible symptom to a repeatable check.
7. [Teaching workshop](references/teaching.md) includes a final project, a sample solution and a twenty-point assessment.

## What to expect

A request for a prompt produces text you can inspect before using it.
If you also ask the assistant to build something, its ability to edit files and run tests depends on the tools available in that session.
Use invented examples while learning and remove private information from screenshots before sharing them.

## Origins and further reading

This skill adapts the Persian textbook **از ایده تا اجرا** by **دکتر دوریان گلیچ** into a practical coaching workflow.
The book grew out of [Matthew Berman’s analysis of xQc’s experiments](https://www.youtube.com/watch?v=I_DQY3v5Hfo).
The scenarios and practice numbers here are teaching examples.

- [ElevenLabs](https://elevenlabs.io/blog/xqc-elevenlabs-mcp) documents how xQc described narration, effects and music.
- [XQC-SWARM](https://github.com/malonehedges/XQC-SWARM) offers an independent interpretation of his shorthand for coordinating coding agents.
- [MindStudio](https://www.mindstudio.ai/blog/xqc-ai-vibe-coding-streamer) explores the broader game-building workflow.
