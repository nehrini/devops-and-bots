---
layout: post
title: "Draw It Before You Build It"
redirect_from: /2026/12/05/draw-it-before-you-build-it.html
date: 2026-12-05 06:00:00 +0000
description: "Part 2 of Night Shift Engineering: when AI can build almost anything in seconds, good design decisions matter more than ever. Plus a 3am lesson in what happens when they are missed."
---

*Part 2 of Night Shift Engineering: when AI can build almost anything in seconds, good design decisions matter more than ever. Plus a 3am lesson in what happens when they are missed.*

## Nobody gets paged for a diagram

In platform engineering, we have a saying. Well, I have a saying. The cheapest outage is the one you find on a whiteboard.

I have been paged at 3am for systems that were built first and designed later. Usually by someone who said "we'll tidy it up after launch". They did not tidy it up after launch.

So when I started trying to build things on night shifts, purely to learn more, I promised myself I'd do it properly. Design first. Code second. Coffee throughout, ideally warm, realistically not.

That's where Claude Design came in.

## So what actually is Claude Design?

The short version: you describe what you want in plain English, and Claude draws it for you. Screens, prototypes, slides, one-pagers.

The slightly longer version:

**You give it something to start from.** A prompt, a rough sketch, a screenshot of something you like, an existing document. If your team has a design system (the agreed colours, fonts and buttons), it can work from that too.

**It gives you something you can click.** This was the bit I didn't expect. These aren't flat pictures. The prototypes actually work. You tap a button and something happens.

**You change it the way you'd change a colleague's work.** Chat for the big changes ("make this calmer"). Leave a comment on one specific button for the small ones. Or just drag things around yourself.

**You take it with you when you're done.** Export it as a PDF, slides or a web page, share a link, or hand it straight over to Claude Code to turn into a real build. That handover is my favourite bit, and it gets a whole chapter in the book.

It's available on every Claude plan, including the free one, which is good news for anyone currently living on a maternity leave budget.

## Start with the end in mind

Here's the trap. A tool that can draw anything in seconds makes it very tempting to just start asking for things. "Add a screen." "Add another screen." "Ooh, what if it also did this."

That's not designing. That's scope creep with nice fonts.

So before I typed a single prompt, I did what I'd do for any new platform at work. I answered a few boring questions first.

**What moment is it for?** Not "everyone, all the time". One real moment. I designed for the most tired version of me. Fewer words. Bigger buttons. Nothing that needs two hands or a fully awake brain.

**What does version one not do?** The first thing I tried had no backend at all. No servers, no accounts, nothing to keep running. Nothing to page me. Every SRE instinct in my body approved.

**What does done look like?** If I can't say when it's finished, it will never be finished. I wrote down the handful of things it had to do well, and parked everything else on a "later" list.

**Light and dark from day one.** Dark mode isn't a nice-to-have at 3am. I learned this the hard way, which we'll get to. And while I was there, I checked the text was easy to read, even on a bad day.

**Write the rules down once.** Colours, fonts and spacing go in one place, and everything else points to them. It's infrastructure as code, but for colours. Change it once, and it changes everywhere. No hunting through a hundred screens for the slightly-wrong shade of pink.

Then, and only then, did I start prompting. And because Claude Design had all of that up front, the first draft was surprisingly close. Not perfect. Close.

## My second 3am incident

**3:02am**

Baby asleep on me. Finally. Laptop open, brightness on its lowest setting, which on this laptop is roughly "small sun".

I ask Claude Design for a first draft. It obliges. Clean, crisp and, crucially, white. Very, very white.

**3:03am**

The screen lights up the room like a stadium. Two tiny eyes open.

*We make eye contact.*

**3:04am**

Fully awake. Fully unimpressed.

**Him** *(from the bedroom)***:** Is that the baby?

**Me:** It's a regression.

**3:50am**

Back asleep, eventually. The design is now in dark mode. Dark mode is now the first thing I check.

* * *

**Lesson learned.** Systems don't run on their own. They stack. My screen was one system, the baby's sleep was another, and the output of one became the input of the other. Nobody designed them to interact. They interacted anyway, loudly.

I've seen this so many times in legacy platforms built without good architectural principles. One small change in one place quietly wakes up something three layers away, and nobody saw it coming because nobody drew the whole picture. Good design anticipates the stack. Now I ask "what else is in the room?" before I ask "what should it look like?"

## The whiteboard is still the cheapest place to fail

None of this is new. Architects draw before they build. Platform teams write design docs before they spin up clusters. What's new is how fast you can get from "here's roughly what I mean" to "here's something you can click".

That speed is brilliant, and it's also the danger. It's now so easy to build the wrong thing beautifully. The thinking still has to come first. The tool just makes the drawing part shorter.

What comes next: the handover. Taking a design and giving it to an AI agent to build, and why it felt exactly like a shift handover in the middle of a major incident. That, and the rest of Night Shift Engineering, is now [becoming a book]({{ "/book/" | relative_url }}).

If you've tried designing with AI, I'd love to know. Did you start with the end in mind, or did you start with "just one more screen"? No judgement. I've been there. At 3am.
