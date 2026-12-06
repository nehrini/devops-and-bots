---
layout: post
title: "Prompting Is Just Writing a Good Ticket"
date: 2026-12-06 08:08:00 +0000
description: "Part 12 of Night Shift Engineering: why \"prompt engineering\" is mostly a skill every good engineer and manager already has, and the ticket template I now use for AI agents at 3am."
---

*Part 12 of Night Shift Engineering: why "prompt engineering" is mostly a skill every good engineer and manager already has, and the ticket template I now use for AI agents at 3am.*

## The worst ticket I ever received

It had a title, technically. The title was "Fix".

The description said: "As discussed."

Nobody remembered discussing it. The person who wrote it was on leave. It was marked urgent.

Every engineer has a ticket like this somewhere in their past. "Make it better." "Doesn't work, please look." "Same as last time." We roll our eyes, we go hunting for context, and we lose half a day working out what someone actually wanted.

Then I started working with AI agents, and realised I'd been writing those tickets myself. At 3am. To a machine.

## "Prompt engineering" is mostly ticket writing

You'll hear a lot about prompt engineering. It sounds like a mysterious new skill, all secret phrases and magic words. (See [Part 5]({{ site.baseurl }}{% post_url 2026-12-05-agentic-ai-for-the-sleep-deprived %}) for my feelings about big words.)

Here's the plain-English version. A prompt is a ticket. You're asking someone capable, who wasn't in the room, to do a piece of work. The clearer the ticket, the better the work.

There are some tricks, sure. But most of what makes a prompt good is exactly what makes a ticket good. And if you've spent years writing, reviewing and refining tickets, you're already further ahead than you think.

## What goes in a good ticket

**The goal, not just the task.** "Add a filter to this list" is a task. "People can't find recent items, so add a filter to show this week's" is a goal. With the goal, a good engineer, or a good agent, can make sensible decisions on the details.

**Context.** What already exists, where to look, what's been tried, what didn't work. An agent starts with a blank memory ([Part 11]({{ site.baseurl }}{% post_url 2026-12-06-my-agent-has-mum-brain-too %})), so anything not in the ticket doesn't exist.

**What done looks like.** A short list of things that must be true when it's finished. If I can't write this, I'm not ready to hand the work over. Neither to a person nor an agent.

**What's out of scope.** The bit everyone skips. And the reason my agent once built a sign-in screen when I asked for a switch ([Part 3]({{ site.baseurl }}{% post_url 2026-12-05-read-the-handover-notes %})).

**The rules.** Anything non-negotiable. Test data only. Don't touch the settings file. Keep the change small.

**An example.** If I want something to look or read a certain way, I show one. One good example beats three paragraphs of description.

**How to check.** Which checks to run, and what to tell me about anything it couldn't test.

**One ticket, one thing.** A ticket that tries to do five things does all five badly. Same for prompts.

## Before and after

Here's a real-life-shaped example.

**Before:**

> Make the settings page better.

**After:**

> **Goal:** The settings page is hard to scan at a glance. Make it quicker to find things.
>
> **Context:** It has twelve options in one long list. People mostly use the top three.
>
> **Done when:** The three most-used options are at the top. The rest are grouped under clear headings. Nothing is removed.
>
> **Out of scope:** No new options. No changes to how any option works.
>
> **Rules:** Keep the existing colours and fonts. Small change, one pull request.
>
> **Check:** Run the usual checks. Tell me anything you couldn't test.

The first one is eight seconds of typing and a coin toss. The second is two minutes of typing and almost always gets me what I wanted first time. That's the best trade I make all night.

## The bit that's different with agents

There's one big difference between handing a ticket to a person and handing it to an agent.

A person will usually come back and ask. "When you say better, do you mean faster or prettier?" A good engineer pushes back on a vague ticket.

An agent, by default, tends to guess. Confidently. And then build the guess.

So I've added two lines to the end of almost everything I ask:

**"If anything is unclear, ask me before you start."**

**"Before you change anything, tell me your plan."**

The second one is my favourite. It's like a quick refinement session. The agent plays the ticket back to me in its own words, and I can spot the misunderstanding before it's built, not after. It takes thirty seconds and has saved me hours.

## My twelfth 3am incident

**3:19am**

Baby asleep. I'm tired. I start a brand-new session and type, with great confidence:

"Do the thing we talked about earlier."

**3:20am**

The agent, who has never met me before, replies enthusiastically and gets to work.

**3:26am**

It proudly presents a complete rewrite of something I have never talked about, earlier or ever.

**Him** *(rocking the baby, who has now joined us)***:** What were you trying to get it to do?

**Me:** The thing we talked about earlier.

**Him:** Which thing?

**Me:** ...

**Him:** Exactly.

* * *

**Lesson learned.** I had written the "As discussed" ticket. The one I've been complaining about for my entire career. To an agent with no memory of any discussion, in a brand-new session, at 3am.

The agent didn't fail. My ticket did. Now, however tired I am, I use the template. Even when it feels like overkill. Especially when it feels like overkill.

## My 3am ticket template

For anyone who wants it, here's the one I keep on hand:

**Goal:** what I want, and why.

**Context:** what exists, where to look, what's been tried.

**Done when:** what must be true at the end.

**Out of scope:** what not to do.

**Rules:** anything non-negotiable.

**Check:** how to test it, and what to tell me.

**Before you start:** ask me if anything is unclear, and tell me your plan.

That's it. No magic words.

## The oldest skill in the building

Writing a clear ticket has always been one of the most underrated skills in engineering. The best seniors and managers I've worked with are brilliant at it. Their teams build the right thing the first time, because they were asked for the right thing the first time.

AI agents reward exactly that skill, and they punish its absence much faster than any team ever did.

So if you were worried that prompting is some new art you'll never master, relax. If you can write a ticket that a new starter could pick up and run with, you can write a great prompt.

What's the worst ticket you've ever received? I'll start: "Fix. As discussed."
