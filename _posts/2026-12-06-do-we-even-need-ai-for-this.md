---
layout: post
title: "Do We Even Need AI for This?"
date: 2026-12-06 08:25:00 +0000
description: "Part 14 of Night Shift Engineering: after thirteen posts on using AI well, a post on knowing when to leave it out. Why a boring script often beats a clever agent, and how to tell the difference."
---

*Part 14 of Night Shift Engineering: after thirteen posts on using AI well, a post on knowing when to leave it out. Why a boring script often beats a clever agent, and how to tell the difference.*

## "Can we add AI to it?"

If you've been in a planning meeting in the last year, you've heard it.

It doesn't matter what "it" is. A dashboard. A form. A report that runs every Monday. Someone, usually with great enthusiasm, asks whether we can add AI to it.

I understand the urge. Everyone is talking about AI. (I've written thirteen posts about it. I am part of the problem.) Nobody wants to be the team that didn't.

But after a career spent keeping systems boring and reliable, I've developed a reflex. Whenever I hear "can we add AI to it?", I ask a different question first.

Do we even need it?

## What AI is good at, and what it isn't

Here's the plain-English version.

**AI is brilliant at fuzzy problems.** Messy input. Free text. Things that need a bit of judgement. Summarising a long document. Making sense of a badly written bug report. Explaining why a build failed. The kind of work where the "rule" is hard to write down.

**Rules are brilliant at precise problems.** If this, then that. Every time. Instantly. For free. Restart the service if it stops responding. Send the report every Monday at nine. Reject the form if the date is in the future.

The trouble starts when we use the fuzzy tool for a precise job. It's slower, more expensive, harder to explain, and it might not give the same answer twice ([Part 7]({{ site.baseurl }}{% post_url 2026-12-05-pipelines-but-make-them-ai %}) has opinions on that).

## Six questions before you reach for AI

**Is the answer always the same?** If the same input should always give the same output, you want a rule, not an agent. Predictable beats clever.

**Can you write the rule down?** If you can describe it in a sentence starting with "if", you can probably write it as a simple piece of code. Do that.

**Is the input messy?** Free text, varied formats, things people typed in a hurry. This is where AI genuinely earns its place.

**How often does it run?** A script that runs a million times costs almost nothing. An AI that runs a million times sends you a very interesting bill.

**What does a mistake cost?** If a wrong answer is cheap and easy to fix, AI can have a go. If a wrong answer is expensive or dangerous, either use a rule or keep a human firmly in charge.

**Does it need to explain itself?** In healthcare, and plenty of other places, "why did it do that?" needs a clear answer. A rule can point to the line that made the decision. AI is getting better at explaining itself, but "it seemed likely" isn't an audit trail.

## Some examples from my world

**A service stops responding, so restart it.** Rule. This has been solved for years. An agent here is just a slower, pricier way of doing the same thing.

**A build fails with a four-thousand-line log.** AI. Reading the mess and telling me the one line that matters is exactly what it's good at.

**Renew a certificate before it expires.** Rule. On a schedule. Boring, and it should stay boring.

**Sort a pile of free-text bug reports into categories.** AI, with a human checking the results. Messy input, judgement needed, mistakes are cheap to fix.

**Check every config file follows the team standard.** Rule. A simple automated check does this perfectly, every time.

**Write the first draft of a postmortem from the incident timeline.** AI. A human then edits it, because the important bits are the judgement calls.

## The best of both

Here's my favourite trick, and it's the one I'd most like people to take away.

Use AI to *write* the boring automation. Then let the boring automation *run*.

Ask an agent to write the script that renews certificates, or the check that validates config files. Review it properly ([Part 4]({{ site.baseurl }}{% post_url 2026-12-05-my-new-junior-engineer-never-sleeps %})). Then that simple, predictable script runs forever, cheaply, giving the same answer every time.

AI as the builder, not the thing that runs every day. You get the speed of AI where it helps, and the reliability of boring code where it matters.

## My fourteenth 3am incident

**2:52am**

Baby asleep. I have a recurring problem. I put the washing on, and then completely forget it exists until it smells. (See [Part 11]({{ site.baseurl }}{% post_url 2026-12-06-my-agent-has-mum-brain-too %}) for the state of my memory.)

I decide to solve this. Properly.

**3:40am**

I have built an agent. It knows when I usually put the washing on. It works out how long the cycle takes. It decides the right moment to remind me. It writes me a friendly, encouraging message, slightly different each time, so it doesn't feel repetitive.

I am very proud of it.

**3:41am**

I show Him.

**Him:** What does it do?

**Me:** It reminds me to take the washing out.

He picks up his phone and sets a timer for an hour and a half.

It takes four seconds.

**Him:** Like that?

**Me:** Mine's more... personal.

*It was not more personal. It was more expensive.*

* * *

**Lesson learned.** I'd spent nearly an hour building a clever answer to a problem that already had a perfectly good, completely boring one. Same input every time. A rule you can write in a sentence. Runs often. Costs nothing if it's a timer. Every one of my six questions said "don't use AI". I didn't ask them, because building the agent was more fun.

That's the trap. Not that AI can't do the job. That it's more interesting to use it, so we reach for it before we've asked whether we should.

## Boring is still a feature

I've worked with some brilliant senior engineers. The thing they had in common wasn't that they always used the newest tool. It was that they knew when not to.

AI is the most exciting tool I've picked up in years. That's exactly why it's worth pausing before using it. The question isn't "can AI do this?" It almost always can. The question is "is AI the simplest thing that works?"

Sometimes the answer is yes. Often, it's a timer.

What's the best "let's add AI to it" project you've seen that really should have been a script? I promise not to judge. I built a washing machine agent.
