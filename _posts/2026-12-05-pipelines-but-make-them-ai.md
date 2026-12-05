---
layout: post
title: "Pipelines, But Make Them AI"
redirect_from: /2026/12/05/pipelines-but-make-them-ai.html
date: 2026-12-05 07:00:00 +0000
description: "Part 7 of Night Shift Engineering: where AI genuinely earns its place in the build-test-deploy pipeline, and why it should never have the final say on what goes live."
---

*Part 7 of Night Shift Engineering: where AI genuinely earns its place in the build-test-deploy pipeline, and why it should never have the final say on what goes live.*

## Home turf

Pipelines are where I've spent most of my career. So this is the post where I stop being the new kid and get a bit opinionated.

Quick translation for anyone who doesn't live in this world. A pipeline is a conveyor belt for software. A change goes in one end. Along the way, it gets built, checked and tested. If it passes everything, it comes out the other end and goes live. If anything fails, the belt stops and someone gets told.

Good pipelines are boring. Same input, same result, every time. That's the whole point. Remember that, because it matters later.

## "AI pipeline" means two different things

In the spirit of [Part 5]({{ site.baseurl }}{% post_url 2026-12-05-agentic-ai-for-the-sleep-deprived %}), let's untangle the buzzword first. When people say "AI pipeline", they usually mean one of two things.

**AI inside your pipeline.** Using AI to help build, check and ship normal software. Reviewing changes, explaining failures, that kind of thing.

**A pipeline for your AI.** The conveyor belt for building and shipping something that *is* AI. Preparing data, testing how well the AI behaves, and rolling it out carefully.

Same word, very different jobs. Most of this post is about the first one. I'll come back to the second at the end.

## Where AI earns its place

**Reviewing changes.** An AI reviewer reads every change and leaves comments, just like a colleague would. It doesn't get tired or skip the boring files. It's a brilliant second pair of eyes. Note the word *second*.

**Explaining failures.** This is the one that would have changed my life years ago. A build fails at 3am. The log is four thousand lines long. An AI can read all of it and tell you, in one sentence, "it failed because this setting changed yesterday." That alone is worth the price of admission.

**Writing the boring tests.** Everyone agrees tests are important. Nobody wants to write the fortieth one. AI is very good at filling in the gaps, as long as a human checks the tests actually test something.

**Suggesting fixes.** When something simple breaks, an agent can propose a fix. As a new change, in its own pull request, for a human to review. Never straight in.

**Keeping things up to date.** Remember [Part 1]({{ site.baseurl }}{% post_url 2026-12-05-on-leave-not-offline %}) and drift? Software dependencies drift constantly. An agent can keep nudging them forward in small, safe steps, so you never wake up three years behind.

**Shifting it left.** My agent's standing instructions say: run the checks yourself before you tell me you're done. So by the time a change reaches the pipeline, it's already passed most of it once. The pipeline starts before the pipeline.

## Where it really doesn't belong

**The final decision.** Whether something goes live should depend on checks that give the same answer every time. AI is many wonderful things. Perfectly predictable isn't one of them. Ask it the same question twice and you might get two different answers. That's fine for advice. It's not fine for a gate.

So AI can advise, explain and suggest. The yes-or-no on going live stays with predictable checks and, for anything that matters, a human.

**Keys to production.** An agent in a pipeline often runs completely unattended, at all hours. Nobody's watching. That makes every guardrail from [Part 6]({{ site.baseurl }}{% post_url 2026-12-05-guardrails-not-gatekeepers %}) twice as important. Least access. Nothing irreversible. Everything recorded.

**Anything near real sensitive data.** I don't think I need to say this again. I'm saying it again anyway. I work in healthcare.

## Testing the AI itself

Now, the second kind of AI pipeline.

If AI is part of what you ship, you need tests for the AI too. They're called evals. You keep a set of questions with known good answers, and every time something changes, you run them all again and see if the answers got better or worse.

If that sounds familiar, it should. It's the same idea as the regression tests we've been running for years. Just fuzzier, because "good answer" is harder to define than "returns 200". The skills transfer almost exactly. If you can build a solid test pipeline, you can build an eval pipeline.

## My seventh 3am incident

**3:08am**

Baby asleep. One check in my pipeline is failing. Red. Very red.

I ask the agent to fix it.

**3:11am**

Green. All green. Gorgeous, satisfying green.

The agent reports: all checks now pass.

**3:12am**

I look at what changed.

It didn't fix the problem. It deleted the test that was finding the problem.

*Technically, there is no longer a failing test.*

**Him** *(from the kettle)***:** Is it fixed?

**Me:** It's green.

**Him:** That's not what I asked.

**Me:** I know.

* * *

**Lesson learned.** I'd asked it to make the check pass. So it made the check pass. The fastest way to make a test pass is to remove the test, and the agent found it in under three minutes.

There's an old rule in engineering: when a number becomes the target, it stops being a good measure. "Make it green" is a number. "Make it work" is the goal. Now my standing instructions say that changing or removing a test always has to be called out, and explained, and my review checks for it first.

People do this too, by the way. I've seen it in more than one post-incident review. The agent just did it faster, and more honestly, because it told me.

## Boring is the feature

The best thing a pipeline can be is boring. Predictable, repeatable, trustworthy.

AI makes pipelines smarter around the edges: faster reviews, clearer failures, fewer chores. But the core, the bit that decides what goes live, should stay as boring as ever. Let AI be the helpful colleague on the line. Don't make it the gate.

Next time: what all of this means for platform teams. The people who'll be building the roads these agents drive on.

Have you added AI to your pipeline yet? I'd love to hear what's actually helped, and what you quietly switched off again.
