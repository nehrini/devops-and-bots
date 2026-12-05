---
layout: post
title: "What This Means for Platform Teams"
redirect_from: /2026/12/05/what-this-means-for-platform-teams.html
date: 2026-12-05 07:06:00 +0000
description: "Part 8 of Night Shift Engineering: AI agents are a new kind of engineer on the road, and platform teams are the ones who build the road. Here's what changes, and what doesn't."
---

*Part 8 of Night Shift Engineering: AI agents are a new kind of engineer on the road, and platform teams are the ones who build the road. Here's what changes, and what doesn't.*

## Putting my work hat back on

For seven posts, I've been a tired engineer on a sofa, tinkering one-handed in the dark.

For this one, I'm putting my work hat back on. Metaphorically. The baby won't let me put anything down, literally.

My day job is leading a platform engineering team. If you've never met one, here's the short version. Product teams build the things customers see. Platform teams build the roads those teams drive on: the pipelines, the environments, the guardrails, the shared tools. Our job is to make the right way the easy way, so everyone can go fast without going over the edge.

And there's a new kind of driver on the road.

## More drivers, at all hours

AI agents are about to write, change and ship a lot of software. Not instead of engineers, but alongside them, and at a pace no human team can match.

That means more changes. Smaller changes, hopefully. From more "engineers" than ever before, at every hour of the day and night. (I can personally confirm the night bit.)

Every one of those changes travels on roads that platform teams built. So whether we planned for it or not, we're now building roads for agents too.

## What changes

**Agents are a new kind of customer.** Platform teams have always had customers: the engineers who use what we build. Now some of those customers are agents. And agents read everything literally. Clear docs, clear error messages and written-down standards used to be nice-to-haves. Now they're instructions. If your docs are vague, an agent will fill the gaps with a confident guess. [Part 3]({{ site.baseurl }}{% post_url 2026-12-05-read-the-handover-notes %}) says hello.

**Guardrails become the product.** Everything from [Part 6]({{ site.baseurl }}{% post_url 2026-12-05-guardrails-not-gatekeepers %}), but at the scale of a whole company. A safe, throwaway copy of the system for every change. Least access by default. One-click rollback. Test data on tap. The better these are, the more freedom you can safely give the agents, and the people.

**Every agent needs a name badge.** When something goes wrong, "an AI did it" is not an answer. Each agent needs its own identity, its own limited access, and a record of everything it did. In healthcare, that isn't optional. Everywhere else, it soon won't be.

**Reviewing becomes the bottleneck.** If agents can write ten times more code, someone still has to check it. Human attention is now the scarcest thing in the building. Platform teams can protect it: keep changes small, make automated checks strong, let AI do a first pass, and save human review for the changes that really matter.

**A new line on the bill.** AI isn't free, and it grows quietly. Somebody needs to know who's using what, what it costs, and whether it's worth it. That somebody usually ends up being the platform team. It always is.

**A paved road for AI.** If you don't offer teams an approved, safe way to use AI, they'll each wire up their own. Different tools, different rules, nobody quite sure where the data goes. A good platform offers the approved tools and connections ready to go, so the safe option is also the easy one. Same principle as always. New road.

## What doesn't change

Here's the bit I find most reassuring.

Simple beats clever ([Part 4]({{ site.baseurl }}{% post_url 2026-12-05-my-new-junior-engineer-never-sleeps %})). Design before you build ([Part 2]({{ site.baseurl }}{% post_url 2026-12-05-draw-it-before-you-build-it %})). Explain things so people understand them ([Part 5]({{ site.baseurl }}{% post_url 2026-12-05-agentic-ai-for-the-sleep-deprived %})). The core of the pipeline should be boring ([Part 7]({{ site.baseurl }}{% post_url 2026-12-05-pipelines-but-make-them-ai %})). Small changes, easy rollback, everything recorded.

None of that is new. It's what good platform engineering has always been. Agents don't replace those principles. They raise the stakes on them.

## My eighth 3am incident

**2:34am**

Baby asleep. Feeling ambitious. If one agent is good, surely two is better? I set two of them off on separate tasks at the same time.

**2:41am**

Agent one finishes. Proud. Agent two finishes. Also proud.

**2:42am**

Nothing works.

Both of them had changed the same settings file. Agent two had politely undone half of agent one's work, then added its own. Neither knew the other existed.

**Him** *(squinting at the screen)***:** Are they fighting?

**Me:** They're collaborating.

**Him:** It looks like fighting.

*It was fighting.*

* * *

**Lesson learned.** Two agents, one shared file, no idea the other existed. If you've worked in a growing engineering team, you've seen this exact incident with humans. Two teams, one shared config, a very confusing afternoon.

More agents doesn't just mean more output. It means more coordination. Who owns what. Who's working on what right now. What's shared, and who's allowed to touch it. Those are platform problems, and platform teams have been solving them for years.

The fix, for the record: separate tasks, separate copies, merged one at a time. Like grown-ups.

## Obsolete, apparently

In [Part 1]({{ site.baseurl }}{% post_url 2026-12-05-on-leave-not-offline %}), I was told I'd be obsolete by the time I came back from maternity leave.

Eight posts and a lot of 3am mornings later, here's where I've landed. The skills that matter most for working with AI aren't the flashy ones. They're judgement. Reviewing well. Designing first. Handing over clearly. Building guardrails. Explaining simply. Keeping things boring where boring matters.

That's the job description of a good platform engineer. Platform people might be some of the least obsolete people in the building.

This series isn't going anywhere, and neither are the night shifts. The baby still has strong opinions about sleeping anywhere other than on me, so there's plenty more to come.

If you're on a platform team, I'd love to know: how are you getting ready for agents on your roads? And if you're not yet, what's stopping you?
