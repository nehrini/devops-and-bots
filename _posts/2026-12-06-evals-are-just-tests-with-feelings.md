---
layout: post
title: "Evals Are Just Tests With Feelings"
date: 2026-12-06 08:51:00 +0000
description: "Part 17 of Night Shift Engineering: how you test something that gives a different answer every time, what evals actually are, and why one good try is not a test."
---

*Part 17 of Night Shift Engineering: how you test something that gives a different answer every time, what evals actually are, and why one good try is not a test.*

## Is it nice?

My husband made a roast dinner last Sunday. It was a lovely gesture, given that neither of us has cooked a proper dinner since the baby arrived.

Some things about that roast dinner, I could test. Was the chicken cooked through? Yes. Pass. Was it hot? Yes. Pass. Did it set off the smoke alarm? Only once. Borderline.

Then he asked the real question. "Is it nice?"

There's no pass or fail for that. It depends. Nice compared to what? Nice for a Tuesday? Nice for someone who hasn't slept? (Yes. Extremely.)

Testing AI is a lot like that roast dinner. Some of it you can check with a simple yes or no. A lot of it, you can't.

## Why normal tests struggle with AI

Software testing, the way most of us learned it, is beautifully simple. Same input, same expected output. Pass or fail.

AI breaks that in a few ways.

**It doesn't say the same thing twice.** Ask the same question and you might get different wording every time. Both answers could be perfectly good.

**There's often more than one right answer.** A summary can be written a hundred good ways. You can't check it against one "correct" version.

**"Good" is fuzzy.** Is it clear? Is it accurate? Is it the right length? Is it safe? These aren't yes-or-no questions.

So you can't just write `expected == actual` and go to bed. Which, given how little I go to bed, is quite on brand.

## So what is an eval?

I mentioned evals briefly back in [Part 7]({{ site.baseurl }}{% post_url 2026-12-05-pipelines-but-make-them-ai %}). Here's the fuller plain-English version.

An eval is a collection of example tasks, each with a description of what a good answer looks like. Every time something changes, you run all of them, score the results, and compare against last time.

That's it. It's a regression test for behaviour. Did things get better, worse, or stay the same?

What counts as "something changes"? A new model. A tweak to the instructions. A new tool plugged in ([Part 13]({{ site.baseurl }}{% post_url 2026-12-06-the-universal-plug-socket %})). Anything that might change how the AI behaves.

## Four ways to mark the homework

**Exact checks.** Where there *is* a right answer, check it the normal way. Did it pick the right category? Is the output in the right format? Did the code it wrote actually run? Did the tests pass? These are the cooked-chicken questions. Easy, cheap, and you should use them wherever you can.

**Rule checks.** Things that must always or never be true. It must include a summary at the top. It must never include personal information. It must never invent a link. These catch a lot of problems with very simple code.

**Human judgement.** People look at a sample of answers and score them against a marking scheme. Is it correct? Is it clear? Is it safe? This is slow, and it's the gold standard. It's the "is it nice?" question, asked properly.

**AI as the judge.** You ask a second AI to mark the first one's answers against the same marking scheme. It's fast and it scales. But it has the same weaknesses as any AI, so every so often you check its marking against a human's. Somebody has to mark the marker.

Most good evals use a mix of all four.

## Building a good set of examples

**Start with real examples.** Real questions and tasks, from real use. Not ones you invented at 3am to make yourself feel good.

**Include the hard ones.** The awkward edge cases. The tricky inputs. And especially anything that's gone wrong before. In SRE, every incident should end with a test so it can't happen again. Same here. Every AI mistake becomes a new example.

**Include the "I don't know" ones.** Questions where the right answer is "I'm not sure" or "that doesn't exist". After [Part 16]({{ site.baseurl }}{% post_url 2026-12-06-confidently-wrong %}), you know why.

**Write down what good looks like.** A short marking scheme for each kind of task. If you can't describe good, you can't measure it.

**Small is fine.** Thirty well-chosen examples beat ten thousand random ones. You can grow it over time.

**Run it every time something changes.** Ideally automatically, as part of the pipeline. Before the change goes live, not after.

## The bit that saves money

Here's a lovely side effect. Evals make it safe to change things.

Remember [Part 15]({{ site.baseurl }}{% post_url 2026-12-06-the-ai-bill-is-the-new-cloud-bill %}) and using a smaller, cheaper model for simple jobs? How do you know the cheaper one is good enough? Without an eval, you guess. With one, you run your examples on both models, compare the scores, and decide with actual evidence.

Same for new models that come out every few weeks. You don't have to wonder whether to switch. You run the eval and find out.

## My seventeenth 3am incident

**3:03am**

Baby asleep. I decide my agent's standing instructions are a bit long-winded. I trim them down. Tighter. Cleaner. Much more elegant.

**3:09am**

I try it on one task. The answer is short, sharp, lovely. Better than before, clearly.

Done. Shipped. I am a genius.

**3:10am**

**Him** *(warming a bottle)***:** How do you know it's better?

**Me:** I tried it.

**Him:** How many times?

**Me:** Once.

**Him:** Once?

**Me:** It was a very good once.

**Three days later**

I notice the agent has stopped telling me what it couldn't test. My favourite line, from [Part 3]({{ site.baseurl }}{% post_url 2026-12-05-read-the-handover-notes %}). "Checks pass; not run on a real device." Gone. In my tidy-up, I'd cut the instruction that asked for it.

* * *

**Lesson learned.** One good try is not a test. It's an anecdote. My trimmed instructions were better at the one thing I tried, and quietly worse at something I didn't think to check.

Now I have a small eval: around thirty example tasks, including the ones that have gone wrong before, and a short marking scheme for each. Any change to the instructions, the model or the tools runs against all of them before I call it done. It takes a few minutes. It would have caught this in one.

## The feelings are the point

"Tests with feelings" is a bit of a joke. But it's also true.

AI is often judged on things that feel subjective. Clear. Helpful. Safe. Right for the moment. The trick isn't pretending those don't matter. It's writing them down, carefully, so they're not just *your* feelings at 3am after one good try. A marking scheme turns feelings into something you can measure, repeat and improve.

If you can build a solid test suite, you can build an eval. It's the same discipline, with a little more nuance and a lot more gravy.

How are you testing the AI in your systems? And be honest: how many of you are still on "I tried it once"?
