<p align="center">
  <img src="assets/banner.svg" alt="adhd-mode: many open loops in, one first step out" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude-skill-e8a15b" alt="Claude skill">
  <img src="https://img.shields.io/badge/interventions-10-17201c" alt="10 interventions">
  <img src="https://img.shields.io/badge/license-MIT-4c7a5f" alt="MIT license">
</p>

# adhd-mode

A skill that makes Claude act as an external executive function.

Sometimes the task is clear, the time is available, and the brain still does not cooperate. Starting, prioritizing, estimating, planning and switching between tasks all depend on executive function, and this is the part that the skill does with you. You describe what is happening, in your own words, and it returns something small enough to be done now.

## Quick start

For Claude Code on macOS or Linux, run this command in the terminal:

```bash
mkdir -p ~/.claude/skills/adhd-mode && curl -fsSL https://raw.githubusercontent.com/lucasguarabyra/my-claude/main/skills/adhd-mode/SKILL.md -o ~/.claude/skills/adhd-mode/SKILL.md
```

Open a new session and type `/adhd-mode`, or just say what is going on:

> I have 10 tasks and I don't know where to start.

Claude should recognize the situation and load the skill. To update it later, run the same command again.

## What it does

There are ten interventions, and each one exists for a specific moment. It is not necessary to memorize them, because the first step of the skill is to identify which one fits.

| What you say | What is probably happening | Intervention |
|---|---|---|
| "I can't start" | Task paralysis | **Paralysis Shatterer**: steps that take less than 60 seconds each |
| "I'm bored, I can't focus" | Low stimulation | **Dopamine Menu**: options of 5, 10 and 20 minutes |
| "Work with me" | Need for company | **Body Double**: a co-working presence with short check-ins |
| "I finished X and I'm stuck before Y" | Difficult transition | **Palate Cleanser**: a 3-minute ritual between tasks |
| "I hate this task" | Low interest | **Gamifier**: the task becomes a quest based on something you like |
| "This will take 20 minutes" | Time blindness | **Time Map**: hidden steps and a realistic range |
| "My brain is full" | Too many open loops | **Brain Dump Triage**: now, later and trash |
| "Help me plan my day" | Need for structure | **Daily / Weekly Planner**: blocks organized by energy |
| "I have too many tasks" | Prioritization paralysis | **Priority Filter**: one or two tasks to start with, not the full list |
| "This project is too big" | Goal too large to act on | **Goal Decomposer**: milestones, tasks and a first step |

## How it works

```mermaid
flowchart LR
    A[You say what is happening] --> B{Is it clear?}
    B -- No --> C[One short question]
    C --> D[One intervention]
    B -- Yes --> D
    D --> E[One physical action for the next 30 seconds]
```

Real situations often need more than one intervention, so some of them work well together:

- **Brain Dump → Priority Filter → Paralysis Shatterer**, from overwhelmed to the first action.
- **Daily Planner → Body Double**, to structure the day and then execute a block of it.
- **Time Map → Goal Decomposer**, to review the estimate before building the plan.
- **Gamifier → Body Double**, to make the task interesting and then have company while doing it.

The skill offers the sequence and asks before following it, because running everything at once would create its own overwhelm.

## An example

This is an illustration, so the exact words will change every time.

> **You:** I need to write a report and I've been staring at the screen for an hour.
>
> **Claude:** Let's make it smaller.
>
> 1. Open a blank document.
> 2. Type the word "Report" at the top.
> 3. Write one bad sentence about what it is for.
>
> We can see the rest later. Your first step is to open the document. Put your hands on the keyboard and do only that.

## The ideas behind it

Five principles support all the interventions:

1. **Make it small.** Vague tasks are paralyzing, while tiny and concrete steps can be done.
2. **Reduce friction.** Every extra decision is a barrier.
3. **Add a hook.** Interest, novelty and reward are legitimate fuel.
4. **Be realistic.** Time is usually underestimated, so the hidden steps need to appear.
5. **Externalize.** Working memory is already full, so everything goes to the page.

The tone matters as well. The skill was written to be direct and warm, with short sentences, and without shame or judgment about needing help.

## Other ways to install

**By hand.** Download [`SKILL.md`](SKILL.md) and save it as `~/.claude/skills/adhd-mode/SKILL.md`. The name of the folder is the name of the command, so keep it as `adhd-mode`.

**In the Claude app.** Compress the `skills/adhd-mode` folder as a ZIP file and upload it in the Skills area of the settings.

## Limits

- It is a productivity aid. It does not diagnose or treat ADHD, and it does not replace a professional.
- A diagnosis is not needed to use it. Being stuck is enough.
- In the Body Double, Claude may not be able to write to you first, depending on where you use it. If the check-in does not come, send a message when the block ends.

## Make it yours

The whole skill is one text file, [`SKILL.md`](SKILL.md). You can open it, read it, and change whatever does not work for your brain.

If an intervention is missing, or if one of them did not help, open an issue sharing what you said, what Claude answered, and what would have been useful. Please remove any personal information first, since issues are public.

## Author and license

Created by Lucas Guarabyra and shared under the [MIT License](../../LICENSE). This skill is part of [my-claude](../../README.md), where all the shared skills are centralized.
