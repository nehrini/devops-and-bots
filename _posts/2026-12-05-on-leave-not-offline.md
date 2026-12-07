---
layout: post
title: "On Leave, Not Offline"
redirect_from: /2026/12/05/on-leave-not-offline.html
description: "Part 1 of Night Shift Engineering: being called obsolete, why the SRE in me isn't panicking, and my first 3am incident."
---

*Part 1 of Night Shift Engineering: being called obsolete, why the SRE in me isn't panicking, and my first 3am incident.*

## "You'll be a dinosaur by the time you're back"

It was said with a smile. Somewhere between "Oh, the baby is gorgeous" and "Are you getting any sleep?", someone tilted their head and said it.

"Six months off? With the way AI is going? You'll be obsolete by the time you're back."

I laughed. I said something about dinosaurs being very popular with babies. Then I went home and thought about it for three days straight.

## The fear is fair

Here's the honest bit. It landed.

Every time I open LinkedIn with my one free thumb, someone is announcing a new model, a new agent framework, or a hot take on why everything we know about engineering changed on Tuesday. Everyone is talking about it. Meanwhile, my biggest technical achievement this week was putting a steriliser together without reading the instructions.

I've spent my career in DevOps and SRE, and I now lead platform engineering in healthcare. My whole job is staying one step ahead of the next thing that breaks. Sitting out six months of the fastest-moving stretch tech has ever had felt a bit like going on holiday in the middle of a major incident.

## Obsolescence is just drift

Then the SRE part of my brain woke up. It doesn't need much sleep. It's used to it.

Systems rarely fail overnight. They drift. A config falls a little out of date. A dependency slips a few versions behind. Nobody notices until something pages at 3am.

We don't fix drift by panicking. We fix it by keeping an eye on it and making small, regular changes instead of one giant scary one.

I'm not starting from zero. I've used these tools at work, I've sat in the meetings, I've nodded along to the roadmaps. This isn't about learning AI. It's about getting properly, practically good at it. Little and often.

And it turns out I already have a perfectly good maintenance window.

## My maintenance window starts at 3am

Our baby will only sleep on me. Not in the cot. Not in the very expensive bassinet. On me.

So most nights, somewhere around 3am, I'm awake, pinned to the sofa, with one free hand and a laptop just about within reach. For the first few weeks I spent that time doomscrolling. I now know far too much about strangers' kitchen renovations.

Learning how to use AI effectively at 3am, while a tiny human refuses to sleep anywhere but on my chest, seems like a much better use of that time.

## Every on-call rota needs a runbook

So I wrote one.

**The baby beats the build.** Always. Whatever is running can wait. The baby can't.

**Nothing important after midnight.** I've seen what tired engineers do to production. I've been that tired engineer. I've just never been *this* tired.

**If the nap ends, the session ends.** No "just one more prompt".

**One hand only.** If it needs two hands, it's a daytime problem.

## My first 3am incident

**2:47am**

Baby settled, more or less. I open the laptop one-handed and ask an AI agent to get started on a task. It gets going. Very productive. Very pleased with itself.

**2:58am**

The agent stops and politely asks for my approval before its next step. Sensible. Exactly what I'd want from a new engineer on the team. The button is right there.

The baby has just gone heavy and floppy. The good kind of asleep.

I do not move.

**3:15am**

Still not moving. The agent is still waiting. *Somewhere, a cursor blinks.*

**3:40am**

Baby is properly, deeply asleep. My brain, sensing safety, logs off entirely. I close my eyes "for a second".

**4:58am**

**Him:** Why is the laptop still on?

**Me:** It's doing something.

**Him:** It's not doing anything. It's asking you something.

*It had been asking me something for two hours.*

* * *

In true SRE style, here is the blameless postmortem.

**What happened.** A request sat in the queue for two hours because the only approver was unavailable.

**Root cause.** Mum brain.

**Contributing factor.** About four kilos of sleeping baby.

**What went well.** Nothing broke. Keeping a human in the loop works brilliantly, right up until the human falls asleep.

**Action items.** Work out how much I can safely let an agent get on with on its own. That's a whole chapter in itself, and it's in [the book]({{ "/book/" | relative_url }}).

## On leave, not offline

Maternity leave hasn't switched off the engineer in me. My on-call shifts just start at 3am now, my pager weighs about four kilos, and my postmortems happen over cold coffee.

This series, now [becoming a book]({{ "/book/" | relative_url }}), is where I'll share what I'm figuring out: what's genuinely useful, what's hype, and what goes wrong when you work with AI agents one-handed in the dark. Light on jargon, heavy on 3am.

If you've ever been told you'd fall behind while on leave, I'd love to hear how it turned out for you. And if you're up at 3am too, hello. Put the phone down. Right after you finish reading this.
