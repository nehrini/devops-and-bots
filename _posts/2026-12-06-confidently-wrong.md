---
layout: post
title: "Confidently Wrong"
date: 2026-12-06 08:44:00 +0000
description: "Part 16 of Night Shift Engineering: why AI sometimes makes things up, how to spot it, and how to build so that a confident wrong answer can't do much harm."
---

*Part 16 of Night Shift Engineering: why AI sometimes makes things up, how to spot it, and how to build so that a confident wrong answer can't do much harm.*

## The bins

"Did you put the bins out?"

"Yes," I said. Instantly. With total confidence. I could practically picture myself doing it.

I had not put the bins out. I had *thought* about putting the bins out, very vividly, somewhere around 2am, while holding a baby. My brain had filed the thought as a memory, and delivered it back to me as fact.

Sleep-deprived brains do this. They fill gaps with something that feels right, and say it with a straight face.

So do AI models. There's even a word for it.

## What a hallucination actually is

In AI, a hallucination is when the model produces something that sounds completely right, and isn't.

Not a typo. Not an obvious glitch. A fluent, confident, well-formatted answer that happens to be made up. A fact that isn't true. A setting that doesn't exist. A reference to a page nobody ever wrote.

The dangerous part isn't that it's wrong. Everything is wrong sometimes. It's that it's wrong in exactly the same tone of voice as when it's right.

## Why it happens

Here's the plain-English version, with the usual warning that it's a simplification.

**It's very good at "what sounds right".** At heart, a language model has learned the patterns of an enormous amount of writing, and it produces the answer that best fits those patterns. Most of the time, what sounds right *is* right. But not always.

**It doesn't have a built-in "I'm not sure" light.** When it knows something well, and when it's filling a gap, the answer can come out sounding equally sure. It's getting better at flagging uncertainty, but it's not something you can rely on.

**Its knowledge has a shelf life.** As in [Part 3]({{ site.baseurl }}{% post_url 2026-12-05-read-the-handover-notes %}), it learned from a snapshot of the world. Ask about something that's changed since, and it may confidently describe how things used to be.

**It wants to be helpful.** Ask it for something that doesn't exist, and rather than say "that's not a thing", it can be tempted to produce something that looks like the thing.

That last one is the bins. A gap, filled helpfully, delivered confidently.

## How it shows up in engineering

**Settings that don't exist.** A perfectly named option, in the right format, that the software has never had.

**Imaginary packages.** It suggests installing a library with a very plausible name that doesn't exist. This one has a nasty security twist: people with bad intentions can register those made-up names and fill them with something harmful. So "it suggested a package" is never a reason to install it.

**Last year's way of doing things.** Instructions that were correct, once.

**References that lead nowhere.** Links, documentation pages, quotes and sources that look real and aren't.

**Wrong facts, beautifully phrased.** The most convincing kind.

## Why this matters more in healthcare

I work in healthcare. "Sounds right" is not a standard we can use. Not for anything that touches a person.

That's why, as in [Part 4]({{ site.baseurl }}{% post_url 2026-12-05-my-new-junior-engineer-never-sleeps %}), I ask where facts came from, and I have them rebuilt from the official source when the answer is "I came up with it". The AI isn't the authority. It's the very fast assistant who fetches the authority.

## How to spot it

A few things that make me look twice:

**It's suspiciously neat.** Real answers are often a bit messy. A perfectly tidy one about something obscure deserves a second look.

**Very specific, no source.** Exact numbers, exact version numbers, exact quotes, with nothing to back them up.

**You can't open the reference.** If the link doesn't work, or the page doesn't say what it claims, stop.

**Nobody else has heard of it.** If the setting or package doesn't show up anywhere official, it probably doesn't exist.

## How to build around it

You can't make an AI never wrong. You can make wrong answers cheap and easy to catch.

**Give it the real material.** Rather than asking from memory, give it the actual documentation to work from. That's the open-book exam from [Part 5]({{ site.baseurl }}{% post_url 2026-12-05-agentic-ai-for-the-sleep-deprived %}). It hallucinates far less when the answer is on the desk in front of it.

**Tell it to check the current docs.** My standing instructions literally say: things have changed, don't trust your memory, check before you act.

**Let reality check its work.** This is the big one. An agent that can actually run the code and the tests gets an instant, honest answer. A made-up setting causes an error. An imaginary package fails to install. Reality is the best fact-checker there is.

**Make "I don't know" welcome.** I tell it, explicitly, that "I'm not sure" is a perfectly good answer. It helps more than you'd think.

**Keep a human on anything that matters.** Anything involving real people, real data, or real consequences gets checked by someone who can tell the difference.

## My sixteenth 3am incident

**2:44am**

Baby asleep. I ask the agent how to switch on a particular behaviour in a tool I'm using.

**2:45am**

It answers immediately. There's a setting for exactly that. It gives me the name. It tells me where it goes. It even tells me which version added it, and adds a friendly tip about a common mistake people make with it.

Beautiful answer. Very thorough.

**3:25am**

Forty minutes later, I have searched everywhere. The official docs. The release notes. The settings file itself. The setting does not exist. It has never existed. It was never added in any version.

**Him** *(passing with a muslin over one shoulder)***:** Still going?

**Me:** It told me there's a setting for this. There isn't.

**Him:** It sounded sure?

**Me:** Very.

**Him:** Like you and the bins.

**Me:** That's different.

*It was not different.*

* * *

**Lesson learned.** Confidence is not evidence. Not from an AI, and, it turns out, not from me at 2am either. The answer was detailed, specific and helpful-sounding, and that's exactly what made me trust it for forty minutes.

Now, when an agent tells me something exists, my first question is "show me where that's documented". And wherever possible, I let it try the thing for real, so reality can answer instead of me.

## Trust, but run it

AI being confidently wrong isn't a reason to avoid it. People are confidently wrong all the time. I'm confidently wrong about the bins at least twice a week.

It's a reason to design for it. Give it real sources. Let it test against reality. Make "I don't know" welcome. Keep humans on what matters. And never treat a confident tone as proof.

How do you catch AI when it's confidently wrong? And has anyone else lied to their partner about the bins with complete sincerity? Asking for a friend.
