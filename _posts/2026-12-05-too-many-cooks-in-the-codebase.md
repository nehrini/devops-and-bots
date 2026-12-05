---
layout: post
title: "Too Many Cooks in the Codebase"
date: 2026-12-05 09:14:00 +0000
description: "Part 9 of Night Shift Engineering: a no-jargon guide to agent orchestration, explained through the thing every engineer has lived through: lots of teams working on one old codebase."
---

*Part 9 of Night Shift Engineering: a no-jargon guide to agent orchestration, explained through the thing every engineer has lived through: lots of teams working on one old codebase.*

## You've already done this. With humans.

In [Part 5]({{ site.baseurl }}{% post_url 2026-12-05-agentic-ai-for-the-sleep-deprived %}), I described orchestration in one line: "someone deciding who does what. Basically a project manager." In [Part 8]({{ site.baseurl }}{% post_url 2026-12-05-what-this-means-for-platform-teams %}), two of my agents got into a fight over a settings file.

So it's time to go a bit deeper. And the good news is, if you've ever worked on a big, old codebase with lots of teams, you already understand agent orchestration. You've just been doing it with people.

## Picture the legacy codebase

You know the one.

It's fifteen years old. Four teams work on it. There's a shared settings file that nobody owns and everybody edits. There's one module that only one engineer truly understands, and they're always on holiday. Every release, two teams change the same thing in different ways, and someone spends a Friday afternoon untangling it.

Nobody planned it this way. It just grew. Teams were added. Work was split. The handovers got thinner. And the code ended up shaped exactly like the org chart, with all the gaps in the same places.

Hold that picture. Now swap the teams for AI agents.

## So what is agent orchestration?

One agent can do a lot. But big jobs are often better split up. Orchestration is simply how you organise several agents to work on one bigger goal.

Usually there's a coordinator. It takes the big job, breaks it into smaller pieces, hands each piece to a worker agent, collects what comes back, checks it, and puts it all together.

If that sounds like a tech lead running a project, that's because it is.

I already use a small version of this. When I'm working with Claude Code, it can send a helper agent off to read through some documentation while the main one keeps working, then use the summary that comes back. One goal, two agents, one coordinator. Nobody had to stand up a meeting.

## The four shapes you'll see

There are lots of fancy names for these. Underneath, there are really four shapes, and you've worked in all of them.

**The manager and the team.** One lead agent plans the work and hands out the pieces. Workers do their bit and report back. This is your tech lead at sprint planning, minus the biscuits.

**The assembly line.** One agent designs, the next builds, the next tests, the next reviews. Each passes its work to the next. This is every organisation where work goes from team to team to team. It works, as long as every handover is good. [Part 3]({{ site.baseurl }}{% post_url 2026-12-05-read-the-handover-notes %}) has opinions on that.

**Everyone at once.** Several agents tackle separate pieces at the same time, and the results get merged at the end. This is four teams working on four different modules in parallel. Brilliant when the pieces are truly separate. Chaos when they're not.

**The second opinion.** One agent does the work, another checks it. This is code review. The four-eyes rule. It's the simplest shape, and honestly one of the most useful.

## What goes wrong is exactly what goes wrong with teams

This is the bit that made me laugh, at 3am, quietly, so as not to wake anyone.

**Two cooks, one pot.** Two agents change the same file and undo each other's work. Exactly like two teams editing the shared settings file in the same release. The fix is the same too: clear ownership, each agent working on its own copy, and changes merged one at a time.

**Lost in the handover.** Each agent only sees its own slice of the job. Context gets lost every time work is passed along, like a game of telephone. The worker builds exactly what it was told, which isn't quite what was meant. Every legacy codebase is full of features built this way.

**Nobody owns the glue.** Each agent does its part perfectly, and the parts don't fit together. In teams, this is the shared library nobody owns. In orchestration, the coordinator has to own putting it all together, and checking the whole thing works, not just each piece.

**More isn't faster.** There's an old rule in software: adding people to a late project makes it later. Every new person adds conversations, handovers and confusion. Agents are the same. More agents means more coordination, more merging, and more to review. Past a certain point, you're not going faster. You're just busier.

**More isn't cheaper.** Every agent costs money to run. Ten agents at once is roughly ten times the bill. The finance team will notice before you do.

## My ninth 3am incident

**2:58am**

Baby asleep. I want to change the wording on one button.

I'm feeling fancy, so I ask the coordinating agent to "organise the work".

**3:02am**

It has organised the work. Six helper agents. One to research best practice for button wording. One to check consistency across every screen. One to review accessibility. One to write the change. One to test it. One to review the others.

**3:15am**

Six reports. Two of them disagree. One has quietly reworded three other buttons nobody asked about.

**Him** *(passing with a bottle)***:** How many of them are there now?

**Me:** Six.

**Him:** For a button?

**Me:** It's a very important button.

*It was not a very important button.*

**3:16am**

I close everything and change the word myself. It takes eleven seconds.

* * *

**Lesson learned.** Orchestration has overhead, and I'd used a whole project team for a one-line change. It's like setting up a cross-team working group to fix a typo. Everyone's busy, nobody's wrong, and the typo is still there.

My rule now: start with one agent. Only split the work when the pieces are genuinely separate and genuinely big. If I wouldn't split it across two human teams, I don't split it across two agents.

## Organise the agents like you'd organise people

Here's the part I find really encouraging. The skills you need to orchestrate agents well aren't new. They're the skills of anyone who's ever run a multi-team project on an old codebase.

Break work into pieces that really are separate. Give each piece a clear owner. Write good handovers. Have someone own the whole, not just the parts. Keep the team as small as the job allows.

If you've survived a legacy codebase with four teams and one shared settings file, you're more qualified for this than you think.

What's the worst multi-team mess you've seen on a legacy codebase? I suspect the agents will be making the same mistakes soon. Let's compare notes.
