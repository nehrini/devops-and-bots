---
layout: post
title: "Agentic AI for the Sleep-Deprived"
redirect_from: /2026/12/05/agentic-ai-for-the-sleep-deprived.html
date: 2026-12-05 06:47:00 +0000
description: "Part 5 of Night Shift Engineering: a no-jargon guide to what agentic AI actually is, and why the person using the biggest words isn't always the expert in the room."
---

*Part 5 of Night Shift Engineering: a no-jargon guide to what agentic AI actually is, and why the person using the biggest words isn't always the expert in the room.*

## Nod and smile

You've met him. Every conference, every meetup, every LinkedIn comment section has one.

"We're leveraging autonomous multi-agent orchestration with retrieval-augmented, tool-using LLMs over a federated context layer."

Everyone nods. Nobody asks what it does. I certainly didn't, the first time. I nodded with the best of them and went home and quietly searched half the words.

Here's the thing I've learned since. Big words are easy. I can do it too.

## How to sound brilliant in AWS

Give me a junior engineer and thirty seconds, and I can say this with a completely straight face:

"What we need is a highly available, multi-AZ, multi-region architecture with synchronous data mirroring."

Sounds impressive. They'll nod. They might even write it down.

Here's what it means in plain English: "If one data centre goes down, another one takes over. And every time we save something, it gets saved in two places at once, so nothing gets lost."

That's it. That's the whole sentence.

And here's the bit that should worry you. The fancy version can hide a bad idea. Saving everything in two places *at the same time*, in two different parts of the world, means every save waits for a round trip across a continent. It can be slow and very expensive, and it's often not what you need. A junior who's been dazzled by the words won't think to ask. A junior who heard the plain version might say, "Hang on, do we really need that?"

Which is exactly the question you want them asking.

## Good seniors turn the volume down

The best senior engineers I've worked with all have one thing in common. They don't explain to show what they know. They explain so the other person understands.

They watch your face. They notice when you've gone quiet. They swap the acronym for an example. They say "it's a bit like..." a lot.

That's not dumbing down. That's the hard part. Anyone can repeat a term. Explaining it simply means you actually understand it, all the way down.

So, in that spirit, here's the guide I wish someone had handed me. No big words. Or at least, every big word comes with a translation.

## So what actually is agentic AI?

**A chatbot answers. An agent does.** You ask a chatbot how to fix a leaky tap, and it tells you. An agent is someone standing in your kitchen with a spanner. Same knowledge, very different level of trust needed.

**It works in a loop.** Give an agent a goal, and it goes round: make a plan, try a step, look at what happened, decide what to do next. Round and round until it's done, or until it's stuck and needs you. If you've ever worked an incident, you already know this loop. Check the alerts, try something, watch the graphs, try again.

**It needs tools.** On its own, an AI model can only talk. Tools are what let it act: read files, run commands, search the web, click buttons. The tools you give it decide what it can actually do, and what it can actually break.

**It needs context.** It knows nothing about your world unless you tell it. That's why [the handover notes]({{ site.baseurl }}{% post_url 2026-12-05-read-the-handover-notes %}) matter so much.

**It should know when to ask.** A good agent stops and checks before doing anything risky. (Even if, as [Part 1]({{ site.baseurl }}{% post_url 2026-12-05-on-leave-not-offline %}) proved, the person it's asking may be asleep under a baby.)

## The jargon decoder

For the next time someone at a conference says these with a straight face:

**LLM.** Large language model. The "brain" underneath. Very well read, never actually been outside.

**Tool use.** The AI is allowed to do things, not just say things.

**MCP.** Model Context Protocol. A standard way to plug tools into an AI. Think of it as a universal plug socket, so every tool doesn't need its own adapter.

**RAG.** Retrieval-augmented generation. It looks things up before it answers. An open-book exam rather than going from memory.

**Orchestration.** Someone, or something, deciding who does what. Multiple agents, one coordinator. Basically a project manager.

**Hallucination.** Confidently making things up. I've been doing this since the baby arrived, mostly about what day it is.

**Context window.** How much it can hold in its head at once. Like me at 3am: less than you'd hope, and the first things in are the first things to go.

That's most of it. Honestly. The rest is mostly these words rearranged.

## My fifth 3am incident

**3:26am**

Baby asleep. Him awake, for once, keeping me company. He asks what I've been reading about all these nights.

I decide to explain agentic AI. Properly.

**3:27am**

I'm three minutes in. I have said "orchestration" twice and "tool-calling loop" once. I am, for the first time in weeks, feeling extremely smart.

**3:30am**

**Him:** So it's a to-do list that does itself, and asks you before it does anything stupid?

**Me:** ...

**Me:** Yes.

**Him:** Why didn't you just say that?

*Silence. A tiny snore from the baby. Even the baby got it.*

* * *

**Lesson learned.** I'd fallen straight into the exact trap I'm writing about. Three minutes of jargon, beaten by one sentence from someone who'd been listening. The words weren't helping him understand. They were helping me feel clever.

The test of whether you really get something isn't whether you can say it impressively. It's whether a tired person at 3am walks away understanding it.

## The quietest person in the room

So next time someone is throwing around big words about AI, try asking three simple questions.

What does it actually do? What happens when it gets it wrong? And who decides what it's allowed to do on its own?

The real experts will light up and give you a clear answer. The others will reach for more words.

And that last question, who decides what it's allowed to do, is where I'm going next. Guardrails, and why the answer matters so much more in some industries than others.

Have you got a favourite piece of jargon that turned out to mean something very simple? Share it below. Bonus points if you once used it to sound clever. I won't judge. I said "orchestration" to my husband at 3:27am.
