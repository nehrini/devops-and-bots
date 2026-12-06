---
layout: post
title: "The AI Bill Is the New Cloud Bill"
date: 2026-12-06 08:32:00 +0000
description: "Part 15 of Night Shift Engineering: what you're actually paying for when you use AI, why the bill surprises people, and the lessons from the cloud bill that apply all over again."
---

*Part 15 of Night Shift Engineering: what you're actually paying for when you use AI, why the bill surprises people, and the lessons from the cloud bill that apply all over again.*

## "Who left this running?"

Every platform engineer has a cloud bill story.

Mine starts on a Monday morning with a message in the team channel. "Who spun up this EC2 on-demand instance on Friday?" Nobody had. Or rather, somebody had, for a quick test, and then gone home for the weekend. It ran the entire time, doing absolutely nothing, very expensively.

We learned a lot from those early cloud bills. Mostly the hard way.

I'm getting the strangest sense of déjà vu. Because the AI bill is the new cloud bill, and a lot of teams are about to learn the same lessons all over again.

## What you're actually paying for

Here's the plain-English version.

**You pay for words.** AI is charged by how much text goes in and how much comes out. It's measured in tokens, which are roughly bits of words. A short question is a few tokens. A long document is thousands.

**Reading and writing are priced differently.** What you send in, and what the AI writes back, usually have different prices. The writing tends to cost more.

**Agents read a lot.** This is the bit that surprises people. An agent doesn't just read your question once. On every step, it re-reads the conversation so far, plus the files, plus the results of everything it's tried. Remember the desk from [Part 11]({{ site.baseurl }}{% post_url 2026-12-06-my-agent-has-mum-brain-too %})? Every step, it reads the whole desk again. The fuller the desk, the more each step costs.

**Bigger models cost more.** The most powerful models are brilliant, and priced accordingly. Smaller, faster models are much cheaper, and perfectly good at plenty of jobs.

**Some plans have limits, some don't.** A personal subscription usually comes with a usage limit. Hit it, and you wait. A company paying per use often has no ceiling at all, unless someone sets one. Which is exactly how cloud bills used to work.

## Why the bill surprises people

**One question becomes fifty steps.** You ask an agent to do one thing. It plans, reads, tries, checks, retries. Each of those is a trip to the AI, and each trip is billed. And if you've got several agents working together ([Part 9]({{ site.baseurl }}{% post_url 2026-12-05-too-many-cooks-in-the-codebase %})), multiply.

**Loops cost money.** My overnight agent from [Part 10]({{ site.baseurl }}{% post_url 2026-12-05-whos-on-call-for-the-agents %}) that tried the same fix hundreds of times? Every one of those attempts was on the bill.

**The biggest model for everything.** Using the most powerful model to rename a file is like getting a taxi to the end of your driveway. It works. It's just a strange use of money.

**Everything on the desk, every time.** Stuffing whole documents into every request, "just in case", means paying to re-read them on every single step.

**Nobody owns it.** One shared key, used by six teams, with no way to tell who spent what. The month-end bill arrives, and everyone looks at each other.

## The cloud lessons, again

The good news is that platform teams already know how to fix this. We just have to remember.

**Know who's spending.** In cloud, we tagged everything with a team and a purpose. Do the same with AI: separate keys or labels for each team, each agent, each kind of task. You can't manage what you can't see.

**Set budgets and alerts.** A spending limit, and alerts well before you hit it. Not a surprise at the end of the month. A nudge halfway through.

**Pick the right size.** In cloud, we stopped running everything on the biggest servers. Same with models. Use the big one for hard problems. Use a smaller, cheaper one for simple jobs. Most work is simple jobs.

**Measure cost per task.** The total bill tells you very little. The cost of each job tells you everything. If one kind of task suddenly costs ten times more, something has gone wrong.

**Turn off what you're not using.** Scheduled agents nobody looks at any more. Test setups left running. The AI version of the Friday instance.

**Show people what they're spending.** When teams can see their own costs, they make better choices. Nobody likes being top of the spending chart for renaming files.

## Cost isn't the enemy

I want to be clear about one thing. Spending money on AI is not bad.

An agent that costs a few euro and saves an engineer a day of work is an absolute bargain. Nobody should be scared off by the bill.

The problem isn't spending. It's spending without knowing. An agent that costs a few euro to do what a free timer could do ([Part 14]({{ site.baseurl }}{% post_url 2026-12-06-do-we-even-need-ai-for-this %})) isn't a bargain. It's a washing machine agent.

The goal is the same as it always was with cloud. Spend on purpose.

## My fifteenth 3am incident

**12:55am**

Baby asleep. Big night planned. I set the most powerful model on the job, because why wouldn't I? I want the best.

**1:00am to 3:20am**

I use it for everything. Hard problems. Easy problems. Renaming things. Tidying up wording. Asking it what day it is. (In fairness, I genuinely didn't know.) One very, very long conversation.

**3:31am**

Mid-task, a message appears.

"You've reached your usage limit. It resets at 8am."

**3:32am**

**Him** *(feeding the baby, who has woken up for a snack)***:** What's wrong?

**Me:** It's stopped. I've used up my allowance.

**Him:** So it's gone to sleep until eight?

**Me:** Yes.

**Him:** Lucky thing.

* * *

**Lesson learned.** I'd used my most expensive tool for every job, in one giant conversation where every step re-read everything that came before. I wasn't spending on purpose. I was spending by default.

The limit was a gift, honestly. It's a built-in budget. At work, there often isn't one, and the same night would have quietly turned into a line on someone's bill.

Now I use the big model for hard problems and a smaller one for small jobs. I start fresh sessions instead of one marathon. And I keep an eye on my usage before it keeps an eye on me.

## Spend on purpose

The cloud taught us that easy access to powerful things is wonderful, and expensive if nobody's watching. AI is the same story, just faster.

So tag it. Budget it. Right-size it. Measure the cost of each job. Turn off what you don't need. And make sure the people spending can see what they spend.

None of this is new. It's the cloud bill, wearing a new outfit.

What's your best cloud bill horror story? I have a feeling the AI versions are being written right now.
