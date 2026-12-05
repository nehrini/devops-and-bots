---
layout: post
title: "Read the Handover Notes"
redirect_from: /2026/12/05/read-the-handover-notes.html
date: 2026-12-05 06:30:00 +0000
description: "Part 3 of Night Shift Engineering: handing a design over to an AI agent to build, and why a good handover matters as much for agents as it does for people."
---

*Part 3 of Night Shift Engineering: handing a design over to an AI agent to build, and why a good handover matters as much for agents as it does for people.*

## Every incident starts with a bad handover

Ask any SRE about their worst night on call, and somewhere in the story there's a handover.

"Oh, didn't anyone tell you about the dependency?"

No. Nobody told me about the dependency.

I've given hundreds of handovers and received hundreds more. The good ones are boring. What's running, what's changed, what's broken, what not to touch, and who to call. The bad ones are a thumbs-up emoji and "all quiet, should be fine".

It was never fine.

So when the time came to hand a design over to an AI agent to actually build, I treated it exactly like a primary on-call handover. Turns out that was the right instinct.

## From drawing to building

Quick recap. In [Part 2]({{ site.baseurl }}{% post_url 2026-12-05-draw-it-before-you-build-it %}), I designed things in Claude Design before writing any code. You end up with clickable prototypes that look and behave the way you want.

Claude Design has a "Handoff to Claude Code" option built in. You can send the work to Claude Code on your own laptop or on the web, and it picks up from the design itself rather than starting over from a screenshot.

That's the plumbing. The plumbing is the easy bit. The hard bit, as ever, is the notes.

## What goes in a good handover

An AI agent is a bit like a very fast, very keen engineer who has just joined the team. Brilliant. Tireless. Has never seen your system before and will cheerfully fill any gap in the notes with a confident guess.

So the gaps are where you put the effort. Here's what I put in mine.

**What it should look like.** The designs themselves, with a clear instruction: use these as a reference, not as code to copy line by line. A prototype proves an idea. It isn't the thing you ship.

**What it should do, in plain words.** Screen by screen, what happens when you tap what. If I couldn't explain it in a sentence, the agent definitely couldn't build it.

**The rules.** Colours, fonts and spacing, written down once (hello again, infrastructure as code for colours). Plus the non-negotiables. Where data lives. What must never happen.

**What's out of scope.** A list of open questions and things deliberately left for later. If you don't say "not yet", an eager new starter will helpfully build it anyway. Ask me how I know.

**How to check its own work.** Which checks to run before saying "done", and an honest note of anything it couldn't test. My favourite line from an agent so far: "checks pass; not run on a real device". That's a better handover than I've had from some humans.

## The agent's knowledge has a shelf life

This one surprised me.

AI models learn from a snapshot of the world, and then the world keeps moving. Software tools change constantly. So an agent can be completely confident about how something works, and be confidently out of date.

It's the contractor who last worked here two years ago, walking in and heading straight for a server we decommissioned in 2024.

The fix is simple. Alongside the handover, I keep a short set of standing instructions for the agent. The first one is essentially: "Things have changed. Don't trust your memory. Check the current docs before you touch anything." Every SRE has written that sentence in a runbook at some point. It turns out agents need it too.

## Handovers aren't one-off

My first handover was not my last. I went through three versions before things settled.

Every time the design changed, the handover notes changed with it, and I marked what was new since the original design. Every rotation, every handover. That's how you avoid the "oh, didn't anyone tell you" moment, whether you're handing over to a person or to an agent.

## My third 3am incident

**2:51am**

Baby asleep. Handover notes done, or so I think. I ask the agent for one small thing: a settings page with a single switch on it.

One switch.

**2:53am**

It's off. Files appearing, very keen. The baby starts doing that twitchy pre-wake wriggle, so I look away for some emergency shush-and-sway.

**3:20am**

I look back.

The settings page is there. So is the switch. So is a sign-in screen. And a way to create an account. And a four-slide welcome tour with a little progress bar. And, for good measure, a second dark mode toggle. At least someone learned from Part 2.

*None of which I asked for.*

**Him** *(passing on the way to the kettle)***:** That looks great. What does it do?

**Me:** I asked for a switch.

**3:45am**

Everything except the switch is gone. My handover notes have a new line at the top. It is short, polite and in capitals.

* * *

**Lesson learned.** An agent's default setting is helpful, and helpful without boundaries is just scope creep at machine speed. The worst part is that every extra thing it built was perfectly reasonable on its own. That's what makes it easy to wave through.

We already know how to handle this. It's the same reason we ship small changes in production: small changes are easy to review, and easy to roll back. So now every ask is small, every handover says what's out of scope as clearly as what's in, and I read every change before I keep it. My rule of thumb: if I can't review it with one hand at 3am, it's too big.

## The handover is the job

Here's what I keep coming back to. Working with AI agents isn't really about prompting. It's about handing over well. Clear context, clear boundaries, clear definition of done, and an honest account of what you don't know yet.

Which, if you've ever run an on-call rota, is a skill you already have. It might be the most valuable one you bring.

Next time: working with an agent day to day. Reviewing its work, saying "no, simpler" a lot, and learning when to trust it.

What's the worst handover you've ever received? I'll go first: "should be fine". Your turn.
