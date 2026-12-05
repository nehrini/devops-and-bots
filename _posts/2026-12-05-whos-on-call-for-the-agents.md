---
layout: post
title: "Who's On Call for the Agents?"
date: 2026-12-05 13:11:00 +0000
description: "Part 10 of Night Shift Engineering: an SRE's guide to keeping an eye on AI agents, why they fail so differently from normal software, and what to actually watch."
---

*Part 10 of Night Shift Engineering: an SRE's guide to keeping an eye on AI agents, why they fail so differently from normal software, and what to actually watch.*

## Mostly vibes

I have spent my career making sure someone is watching.

Servers, databases, pipelines, networks. Every one of them has dashboards, alerts and an on-call rota. If it goes wrong at 3am, a phone buzzes, and a sleepy human goes and looks.

Then I started working with AI agents, and asked a simple question. Who's on call for these?

In a lot of places, the honest answer right now is: nobody. The monitoring is mostly vibes. If the agent seems busy, it must be fine.

As an SRE, that makes my eye twitch. So this post is about fixing it.

## Agents fail differently

Normal software is quite polite when it breaks. It crashes. It throws an error. A light turns red. Agents are sneakier.

**It doesn't crash, it drifts.** An agent can finish a task, report success, and be completely wrong. Everything looks green. Nothing is.

**Same question, different answer.** Ask an agent the same thing twice and you may get two different results. So you can't just alert on "the answer changed". Sometimes changing is fine.

**Busy isn't the same as working.** An agent can get stuck going round in circles, trying the same thing again and again. From the outside, it looks very productive.

**Every thought costs money.** A normal server costs roughly the same whether it's having a good day or a bad one. An agent stuck in a loop can run up a real bill. Cost becomes a way of failing.

So the old question, "is it up?", isn't enough. The new question is "is it actually doing the right thing?"

## The golden signals, translated

SREs have a favourite set of four things to watch on any system. They're called the golden signals (look up Google's SRE book if you fancy some light 3am reading). The good news is they translate surprisingly well to agents.

**Latency: how long it takes.** For an agent, that's how long a task takes from start to finish, and how many steps it needed. A task that normally takes ten steps and is now on step eighty is telling you something.

**Traffic: how much is happening.** How many tasks are running, and how many agents. A sudden jump is worth knowing about, especially if nobody planned one.

**Errors: what went wrong.** Not just crashes. Tools that failed. Tasks abandoned halfway. And my favourite signal of all: how often a human rejects or redoes the agent's work. If people keep throwing the work away, something's wrong, even if every check is green.

**Saturation: how full it is.** For an agent, that's how full its head is (the context window from [Part 5]({{ site.baseurl }}{% post_url 2026-12-05-agentic-ai-for-the-sleep-deprived %})) and how close it is to its spending or usage limits. A full head is where agents start forgetting things. I can relate.

I'd add a fifth for agents: **cost per task.** Not the monthly bill. The cost of each job. That's where loops and runaway agents show up first.

## Leave a trail

When something goes wrong with an agent, the first question is always "what was it thinking?" You can only answer that if it left a trail.

For every task, I want to be able to see the goal it was given, every step it took, every tool it used, what came back, what it decided next, and who approved what.

Think of it like a parcel tracking number. You should be able to follow one task through every stop on its journey, and see exactly where it got lost. In SRE land we call this tracing. Same idea, new passenger.

In healthcare, this trail isn't a nice-to-have. If an agent touched something, you need to be able to show what, when and why. Everywhere else, I suspect it won't be optional for long.

## Alerts that are worth waking up for

Remember alert fatigue from [Part 6]({{ site.baseurl }}{% post_url 2026-12-05-guardrails-not-gatekeepers %})? It applies here too. A few good alerts beat fifty noisy ones. These are the ones I'd actually want my phone to buzz for.

**It's going round in circles.** The same step repeated over and over.

**It's busy but not moving.** Lots of activity, no progress, for longer than a task should take.

**The spend has jumped.** A task costing ten times what it normally does.

**It's somewhere it shouldn't be.** Touching things outside its usual area.

**People keep redoing its work.** The rejection rate is climbing.

## A promise, not a feeling

The last SRE idea I'd steal is the service level objective. It's a simple promise about how good is good enough.

For an agent, it might be: "Nineteen out of twenty tasks are finished without a human needing to redo them." Then you measure it. If you're keeping the promise, the agent gets more freedom. If you're not, you slow down and fix things.

It turns "I think the agent is doing fine" into a number everyone can see. Which is exactly what we did for servers, years ago.

And someone, a real human, still owns it. Agents don't go on call for themselves. Every agent needs an owner, a runbook for when it misbehaves, and a big red button to stop it.

## My tenth 3am incident

**1:12am**

Baby asleep. I give an agent a chunky task and set it going. It'll take a while, so I close my eyes. Just for a second.

**5:03am**

I wake up. The baby is still asleep. This is a miracle. I check on the agent.

It's still going. Very busy. Very productive-looking.

**5:04am**

I scroll back. It hit a problem at around 1:30. Since then, it has tried the same fix over and over. Hundreds of times. Each time, the same result. Each time, it tries again with complete optimism.

**Him** *(from the doorway)***:** Did it finish?

**Me:** It's been very busy.

**Him:** That's not what I asked.

**Me:** You keep saying that.

* * *

**Lesson learned.** Busy is not the same as progress. The agent had been working hard all night and achieving nothing, and nothing was watching it, because I'd only been checking whether it was *running*, not whether it was *getting anywhere*.

Now every long-running task gets three things: a limit on how many times it can repeat the same step, a time limit, and a spending limit. If it hits any of them, it stops and waits for me. I'd rather wake up to a polite "I'm stuck" than to four hours of enthusiastic nothing.

## Someone has to be watching

Agents are joining our systems whether we're ready or not. The question isn't whether they'll go wrong. Everything goes wrong eventually. That's the first thing SRE teaches you.

The question is whether you'll know. Watch the right signals. Leave a trail. Set alerts worth waking up for. Make a promise and measure it. And make sure a real human owns every agent you run.

Someone has to be on call for the agents. Honestly, who better than the people who've been on call for everything else?

How are you keeping an eye on AI in production? I'd love to hear what's actually working, and what still runs on vibes.
