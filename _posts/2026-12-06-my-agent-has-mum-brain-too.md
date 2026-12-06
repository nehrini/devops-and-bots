---
layout: post
title: "My Agent Has Mum Brain Too"
date: 2026-12-06 07:44:00 +0000
description: "Part 11 of Night Shift Engineering: how AI agents remember (and forget), what a context window really means, and how to give an agent a better memory than mine."
---

*Part 11 of Night Shift Engineering: how AI agents remember (and forget), what a context window really means, and how to give an agent a better memory than mine.*

## Exhibit A: the fridge

Last week I found the TV remote in the fridge. Next to the milk. I have no memory of putting it there.

I've also walked into a room, forgotten why, walked out, remembered, walked back in, and forgotten again. I've started sentences to my husband and abandoned them halfway, both of us just staring at each other until the baby made a noise and saved us.

This is mum brain. It's real, it's well documented, and it is not improving.

So I felt a strange sense of kinship when I realised my AI agent has it too.

## How an agent remembers

Here's the plain-English version of how memory works for an AI agent. No jargon, I promise. Well, one bit of jargon, explained.

**It starts every conversation fresh.** An agent doesn't remember yesterday. Each new conversation, it arrives like a brilliant temp on their first morning: very capable, very keen, and no idea what happened before. Unless you tell it.

**Its working memory is the context window.** That's the jargon. It just means everything the agent can "see" right now: your instructions, the conversation so far, the files it's read, the results of everything it's tried. It's like a desk. Everything on the desk, it can use. Anything not on the desk, it doesn't know exists.

**The desk is only so big.** On a long task, the desk fills up. Every file read, every attempt, every error message adds another sheet of paper.

**When it's full, things get squashed.** To make room, older parts of the conversation get summarised. The summary keeps the gist, but details fall out. My own summary of last night is "the baby woke up a lot". Accurate. Not detailed.

**And long conversations get fuzzy.** In my experience, the longer a conversation goes on, the more an instruction from the very beginning starts to feel like a suggestion. Not ignored, exactly. Just a bit... faded.

Sound familiar? Because it's exactly what happens to me between 2am and 5am.

## Lists on the fridge

How do I survive mum brain? Lists. Everywhere. Feed times on a whiteboard. A shopping list on the fridge. A note on the front door that just says "KEYS?".

Agents need the same thing. The fix for a forgetful agent isn't a cleverer agent. It's writing things down in the places it will look.

**Standing instructions.** A short file in the project that the agent reads at the start of every single session. The rules that should never be forgotten go here: how we do things, what never to touch, how to check your work before saying "done". It's the note on the front door. It's read every time, so it never fades. ([Part 3]({{ site.baseurl }}{% post_url 2026-12-05-read-the-handover-notes %}) fans will recognise this.)

**Memory notes.** Some tools let the agent keep its own small notebook between sessions. Mine has notes about how I like to work: that I write in English, that I don't want certain things mentioned, and, after one gentle correction, that this blog series is ongoing and must never be called "the final part". It remembered. Which is more than I can say for where I left my phone.

**The work itself.** Clear commit messages, good handover notes, decisions written down where they were made. If the reason for something lives only in a conversation, it's gone when the conversation ends. If it lives in the work, the next agent (or person) can find it.

**Fresh starts.** One endless conversation is like one endless night shift. By the end, nobody remembers how it started. For a new task, I start a new session, with a clean desk and the standing instructions on top.

**Important things first.** If something really matters for this task, I say it clearly at the start, and I say it again when it matters. Same as telling my husband about the 9am vaccine appointment. Twice. In writing.

## Teams have mum brain too

Here's the bit the SRE in me finds most interesting.

Organisations have exactly the same problem. Remember the legacy codebase from [Part 9]({{ site.baseurl }}{% post_url 2026-12-05-too-many-cooks-in-the-codebase %}), with the one engineer who understands the tricky module and is always on holiday? That's an organisation with a full context window and no notes.

Every team I've worked with forgets. People leave. Decisions get made in meetings nobody wrote up. The reason a setting is locked on version x.y is lost to history, so nobody dares change it.

The cure has always been the same: runbooks, postmortems, decision records, good handovers. Writing things down where the next person will look.

Agents just make the problem impossible to ignore. They forget faster, more often and more honestly than we do. And the fix that helps them, writing things down properly, helps every human on the team too.

## My eleventh 3am incident

**12:30am**

Baby asleep. A long night of work ahead. First thing, I tell the agent clearly: "Don't touch the settings file. Whatever you do."

It agrees. Very sensible.

**1:00am to 3:30am**

We get loads done. Change after change. The conversation gets long. Very long. Somewhere in there, the oldest parts quietly get summarised to make room.

**3:41am**

The agent cheerfully reports it has "tidied up the settings file for consistency".

**Him** *(on the way back from a nappy change)***:** Didn't you tell it not to touch that?

**Me:** At half twelve.

**Him:** So?

**Me:** Half twelve is ancient history. In agent years.

* * *

**Lesson learned.** I'd given my most important rule once, at the very start of a very long conversation, and then expected it to be remembered three hours later. I wouldn't expect that of a person at 3am. I definitely can't expect it of myself.

Rules that matter don't belong in the chat. They belong in the standing instructions, where they're read fresh every time. And a long night of work should be several short sessions, not one marathon. Clean desk, every time.

## Write it down

The funny thing about mum brain is that it's made me better at writing things down than I've ever been. Lists, notes, reminders, whiteboards. Not because I'm organised. Because I have no choice.

Working with agents is the same. You can't rely on them to remember, so you get better at writing things down. Clearer instructions. Better notes. Decisions recorded where they belong.

And it turns out that's just good engineering. For agents, for teams, and for very tired mums looking for the TV remote.

How do you help your agents, or your teams, remember the important stuff? And has anyone else found something truly baffling in their fridge?
