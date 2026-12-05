---
layout: post
title: "My New Junior Engineer Never Sleeps (Unlike Me)"
redirect_from: /2026/12/05/my-new-junior-engineer-never-sleeps.html
date: 2026-12-05 06:37:00 +0000
description: "Part 4 of Night Shift Engineering: working with an AI agent day to day, why \"no, simpler\" is my most-used prompt, and how to decide when to trust it."
---

*Part 4 of Night Shift Engineering: working with an AI agent day to day, why "no, simpler" is my most-used prompt, and how to decide when to trust it.*

## The perfect colleague, on paper

My new team-mate never sleeps, never gets bored, never needs a coffee and never sighs when I ask for the same change for the fourth time.

On paper, the perfect colleague. In practice, a very fast junior engineer with boundless enthusiasm and no sense of when to stop.

I've managed a lot of engineers. I've onboarded a lot of new starters. Working with an AI agent turns out to use exactly the same muscles. The difference is that this one does a week's worth of work before my tea goes cold.

Which means I spend far less time writing, and far more time reviewing.

## Every change gets its own pull request

The first habit I brought from work: nothing goes straight in.

Every change gets its own branch and its own pull request. One idea per change. The agent writes a summary of what it did and why, and I read it before anything is merged. If something was added that wasn't in the original plan, the summary says so, and says who asked for it. (Me. Usually at 3am.)

It sounds like overkill for a learning project. It isn't. It's the reason I can always answer "when did this change, and why?" And it's the reason every mistake so far has been a quick undo rather than an archaeology dig.

## "No, simpler"

If I had to pick my most-used prompt, it wouldn't be anything clever. It would be two words.

"No, simpler."

AI agents love to add. Another option, another setting, another clever little card. Every addition is reasonable. Together, they're a cockpit.

So I regularly go back and ask for less. One summary instead of five separate bits. Show the next three things, with a "see all" for the rest. Fewer words. Fewer taps. My best day of building so far was one where the main change was taking things away.

It's the same instinct as platform engineering. The best platform isn't the one with the most features. It's the one people don't have to think about.

## Trust, but ask for the source

Agents are very good at sounding sure. Being sure and being right are different things, as anyone who has been in a post-incident review knows.

Working in healthcare has made me a little stubborn about this. When an agent gives me a fact, a rule or a list, I ask where it came from. More than once, the honest answer has been "I came up with that myself". The fix was easy: point it at the official source, and have it rebuild from there, with the source written down next to it.

Not because the first version was badly wrong. Because "the AI said so" is not an acceptable answer in a review. In healthcare, or anywhere.

## Shadow, reverse shadow, primary

So when do you trust it?

The same way we bring new engineers onto an on-call rota.

**Shadow.** At first, they watch. You do the work, they learn how the system behaves. For an agent, that's asking it to explain and plan before it touches anything.

**Reverse shadow.** Then they do the work, and you watch every step. For an agent, that's approving each action and reading every change.

**Primary.** Eventually, they take the pager on their own, within clear limits, with you as escalation. For an agent, that's letting it get on with well-defined, low-risk tasks, while the risky stuff still needs your sign-off.

The key word is eventually. And trust is per area, not overall. I'd let it rearrange a screen on its own. I would not let it near anything important without me reading every line.

## My fourth 3am incident

**3:12am**

Baby asleep. I'm looking at a page that's got a bit busy. Too many cards, too many words.

I type my favourite prompt. "Make this simpler."

**3:14am**

The agent reports back, delighted. All checks pass. The page is now much simpler.

**3:15am**

I look at the page.

It is very simple. It is blank. The agent has removed everything on it.

*Technically, it is the simplest it has ever been.*

**Him** *(peering over my shoulder)***:** Minimalist.

**Me:** Go to bed.

**3:17am**

Because it was its own change, on its own branch, undoing it took one click. Then I tried again, and this time I said exactly what simpler meant.

* * *

**Lesson learned.** "Simpler" means something very specific in my head, and absolutely nothing to an agent. It optimised for exactly what I asked, which is the problem. Vague instructions don't fail loudly. They pass all the checks and quietly do the wrong thing.

The fix is the same as with any team: say what good looks like. "Keep these three things, merge these two, remove the rest." And keep every change small and reversible, so that when it goes wrong at 3am, the rollback is boring.

## The skill that matters now

Here's the bit I think about most, on the sofa, in the dark.

Writing code is getting cheaper by the month. Reviewing it, shaping it, and knowing when to say "no, simpler" is not. Those are the skills of a good senior engineer and a good engineering manager. They're also, it turns out, the skills you need to work well with AI.

Which is reassuring for anyone who was told they'd be obsolete.

Next time: guardrails. How much should an agent be allowed to do on its own, and what I've learned from a career spent in places where the answer really matters.

How do you decide when to trust an AI's work? I'd love to hear where you draw the line.
