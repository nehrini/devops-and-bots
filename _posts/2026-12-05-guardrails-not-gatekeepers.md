---
layout: post
title: "Guardrails, Not Gatekeepers"
redirect_from: /2026/12/05/guardrails-not-gatekeepers.html
date: 2026-12-05 06:53:00 +0000
description: "Part 6 of Night Shift Engineering: what an AI agent should be allowed to do on its own, why that matters more than how clever it is, and what healthcare has taught me about getting the balance right."
---

*Part 6 of Night Shift Engineering: what an AI agent should be allowed to do on its own, why that matters more than how clever it is, and what healthcare has taught me about getting the balance right.*

## The question nobody asks at the demo

Every AI demo I've watched shows off what the agent *can* do. Watch it write the code. Watch it fix the bug. Watch it book the meeting.

Almost none of them show what it's *not allowed* to do.

That's the question I ask first. Partly because I'm an SRE, and we're professionally pessimistic. Mostly because I work in healthcare, where the cost of a mistake isn't measured in page views. It's measured in people.

In [Part 5]({{ site.baseurl }}{% post_url 2026-12-05-agentic-ai-for-the-sleep-deprived %}), I said an agent is someone standing in your kitchen with a spanner. This post is about deciding which rooms they get a key to.

## Gates versus guardrails

Platform engineering has a saying I love: guardrails, not gates.

**A gate** is the weekly change approval meeting. Every change waits in a queue until Thursday, a group of busy people skim it, and someone says "looks fine". It feels safe. It mostly makes everything slow, and people quietly find ways around it.

**A guardrail** is the barrier on a motorway. It doesn't stop you driving. It's the reason you can drive fast, because if something goes wrong, it stops you going over the edge.

Agents need guardrails, not gates. And it turns out the easiest gate to build by accident is you.

## The approval trap

When you first start with an agent, it's tempting to approve every single action by hand. It feels responsible.

It isn't, for two reasons.

First, you become the bottleneck. As [Part 1]({{ site.baseurl }}{% post_url 2026-12-05-on-leave-not-offline %}) proved, an agent can wait two hours for a human who has fallen asleep under a baby.

Second, and much worse, you get approval fatigue. Ask anyone the same question fifty times a night and by the fiftieth, they're not reading. They're clicking yes. A safety check that gets rubber-stamped is not a safety check. It's a ritual.

I've watched the same thing happen with alerts for years. Too many alerts, and people stop looking at any of them. Too many approval prompts, same story.

So the goal isn't more prompts. It's fewer, better ones, on the things that actually matter.

## The guardrails I use

**Only the keys it needs.** If a task only needs to read something, it doesn't get to change it. Start with the least access that works, and add more only when there's a reason.

**A small blast radius.** The agent works on its own copy, on its own branch, never directly on the real thing. If it goes wrong, it goes wrong somewhere that doesn't matter.

**Ask before anything you can't undo.** Deleting, sending, publishing, deploying, spending money. These always need a human. Everything that's easy to reverse can move faster.

**Test data only.** No real personal information goes anywhere near an agent I'm experimenting with. Ever. This one is non-negotiable, and in healthcare it's not even a discussion.

**Rules it can't forget.** Standing instructions written down once, which it reads every time. Not a reminder I have to remember to type at 3am.

**A record of everything.** Every change in its own pull request, with a summary of what and why ([Part 4]({{ site.baseurl }}{% post_url 2026-12-05-my-new-junior-engineer-never-sleeps %}) again). If something goes wrong, I can see exactly what happened and when.

## Turn the dial by risk, not by mood

Most agent tools now let you choose how much they ask before acting. Ask before every change. Allow certain safe actions automatically. Or let it run more freely.

The mistake is picking one setting for everything. The trick is matching the freedom to the risk.

**Low risk.** Rearranging a screen, tidying up wording, running checks. Let it get on with it, then review the result.

**Medium risk.** Adding something new that other things depend on. Let it propose, and approve before it goes in.

**High risk.** Anything touching real data, real money, real messages or a live system. A human does it, or a human signs off on every step.

It's exactly how we give access to engineers. Nobody gets production access on day one, and nobody should still need permission to fix a typo in year three.

## My sixth 3am incident

**2:40am**

Baby asleep. Agent busy. I've got it asking before every action, because I'm being responsible.

**2:55am**

Fifteen approvals in fifteen minutes. Yes. Yes. Yes. Yes. I've stopped reading. I'm approving by rhythm, like patting a baby's back.

**2:56am**

Yes.

**2:58am**

Something looks different. All the test data I spent an entire evening setting up is gone. The agent had asked, very politely, whether it could clear it out and start fresh.

I had said yes. Enthusiastically, apparently.

**Him** *(half asleep)***:** You've got that face. What did you break?

**Me:** Nothing real.

**Him:** Then why have you got that face?

**Me:** Because it *could* have been something real.

* * *

**Lesson learned.** The approval prompt didn't save me. I'd approved the exact thing it was warning me about. What saved me were the guardrails I'd set up earlier, on a calm afternoon: it was working on a copy, with test data only, on its own branch. The worst case was a lost evening, not a lost anything else.

That's the whole point of guardrails. They work when you're tired, distracted, or holding a baby. Asking a person to be careful isn't a control. Building it so that a careless moment can't do real damage is.

## Clever is cheap, trust is earned

Here's what I'd say to anyone bringing agents into their team, especially somewhere the stakes are high.

Don't start with "how clever is it?" Start with "what's the worst thing it could do, and have we made that impossible?" Then give it freedom in the places where mistakes are cheap, and keep humans firmly in charge where they're not.

Get that right and you can move fast. Get it wrong and you'll either move slowly, or wish you had.

Next time: pipelines. Where AI actually fits into the build-test-deploy world I've lived in for years, and where it really doesn't.

Where do you draw the line on what an agent can do by itself? I'm especially curious to hear from anyone in a regulated industry.
