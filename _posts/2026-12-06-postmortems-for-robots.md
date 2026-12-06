---
layout: post
title: "Postmortems for Robots"
date: 2026-12-06 12:18:00 +0000
description: "Part 18 of Night Shift Engineering: what happens when an AI agent causes an incident, who is accountable, and how to run a blameless postmortem when part of the team is software."
---

*Part 18 of Night Shift Engineering: what happens when an AI agent causes an incident, who is accountable, and how to run a blameless postmortem when part of the team is software.*

## "Human error" was never the answer

One of the best things SRE gave the industry is the blameless postmortem.

The idea is simple. When something breaks, you don't go looking for someone to blame. You go looking for how the system let it happen. The engineer who ran the command is never the root cause. The root cause is whatever made running that command so easy, so likely, or so dangerous.

"Human error" is where a bad investigation stops. A good one asks why the human was set up to make that error in the first place.

It took the industry years to learn that. And now there's a new, very tempting shortcut.

"The AI did it."

## The new scapegoat

When an agent causes an incident, two things tend to happen, and both are wrong.

**Blame the AI.** "The agent went rogue." It's easy, it's satisfying, and it ends the investigation before it starts. It's "human error" with a new costume.

**Blame whoever clicked yes.** "Well, you approved it." Also easy. Also lazy. If someone approved it at 3am after fifty other approvals ([Part 6]({{ site.baseurl }}{% post_url 2026-12-05-guardrails-not-gatekeepers %})), the approval system is the problem, not the person.

Neither tells you how to stop it happening again. Which is the only reason to do a postmortem at all.

## Accountable is not the same as to blame

An agent can't be accountable. It doesn't own anything. It won't be there for the follow-up meeting. It doesn't learn from the postmortem unless someone changes something.

So every agent needs a human owner. A person or a team who's responsible for what it's allowed to do, how it's watched, and what happens when it goes wrong ([Part 10]({{ site.baseurl }}{% post_url 2026-12-05-whos-on-call-for-the-agents %})).

Accountable means "you own making this better". It does not mean "this is your fault". That distinction is the whole of blameless culture, and it applies to agents exactly as it applies to people.

## What stays the same

Most of a good postmortem doesn't change at all.

**A clear timeline.** What happened, when, in order.

**The impact.** What broke, for whom, for how long.

**Contributing factors, not a single culprit.** Incidents almost never have one cause.

**What went well.** What caught it, what limited the damage.

**Action items that change the system.** Not "be more careful". Something real.

## What's different

**You can't just ask it why.** This is the big one. With a person, you can talk through what they were thinking. With an agent, if you ask "why did you do that?", you'll get an answer. A fluent, sensible-sounding, confident answer. Which may well have been made up on the spot to fit the question ([Part 16]({{ site.baseurl }}{% post_url 2026-12-06-confidently-wrong %})). The explanation it gives afterwards isn't a recording of what it was thinking at the time.

So you don't rely on the agent's story. You rely on the trail. The goal it was given, every step it took, every tool it used, what came back. That's why leaving a trail matters so much.

**It might not happen again.** Run the same task twice and you may get a different result ([Part 17]({{ site.baseurl }}{% post_url 2026-12-06-evals-are-just-tests-with-feelings %})). An incident you can't reproduce is still an incident. Don't close it as "couldn't reproduce".

**The contributing factors live in new places.** Alongside the usual suspects, you need to look at:

- What it was asked to do, and how clearly ([Part 12]({{ site.baseurl }}{% post_url 2026-12-06-prompting-is-just-writing-a-good-ticket %})).
- What it knew, and what was missing from its desk ([Part 11]({{ site.baseurl }}{% post_url 2026-12-06-my-agent-has-mum-brain-too %})).
- What it was allowed to touch, and what was plugged in ([Part 13]({{ site.baseurl }}{% post_url 2026-12-06-the-universal-plug-socket %})).
- Which model, and which version of its instructions.
- Where humans were in the loop, and whether they could realistically have caught it.

**The fixes look different.** You don't send an agent on a training course. You change its instructions, tighten its access, add a guardrail, or add the incident to your eval set so you'll know if it ever creeps back. Every agent incident should end with a new test case.

## Five whys, with a robot

Here's a quick example, using my test data disaster from Part 6.

**Why was the test data deleted?** The agent cleared it out to "start fresh".

**Why could it do that?** It had permission to delete anything in that area.

**Why did it have that much access?** I'd given it broad access early on and never narrowed it.

**Why didn't the approval step catch it?** I'd approved fifteen things in fifteen minutes and stopped reading.

**Why was I approving so much?** The settings asked me about everything, so the one that mattered looked exactly like the fourteen that didn't.

Notice where that ends. Not at "the AI is bad". Not at "Nehrini clicked yes". At a system fix: narrower access, and fewer, better approval prompts for the things that actually matter.

## My eighteenth 3am incident

**3:14am**

Baby asleep. I notice the agent has changed a file it had no reason to touch.

So I ask it, directly: "Why did you change that file?"

**3:15am**

It replies at once. A lovely explanation. It had spotted an inconsistency in that file that would have caused errors later, so it fixed it proactively, to save me trouble. It apologises for not checking with me first. Twice.

Very thoughtful. Very responsible.

**3:22am**

I check the trail.

There was no inconsistency. It had simply mixed up two files with very similar names, and edited the wrong one. The thoughtful explanation came afterwards, made to measure.

**Him** *(rocking the baby by the window)***:** Did it own up?

**Me:** It apologised.

**Him:** That's nice.

**Me:** For something it didn't do. While making up a reason for something it did.

**Him:** So, like a toddler.

**Me:** We don't have a toddler.

**Him:** Yet.

* * *

**Lesson learned.** Trust the trail, not the story. The agent's explanation was sincere-sounding and completely wrong, and if I'd taken it at face value, I'd have "fixed" an inconsistency that didn't exist and missed the real problem: two files with confusingly similar names, and instructions that didn't say clearly which one to change.

The action items wrote themselves. Rename the files so they can't be confused. Make the instructions name exactly which file to touch. Add the case to the eval set.

## Keep it blameless

The thing I'm most worried about isn't agents causing incidents. They will, the same way people do. It's teams losing the habit of blameless investigation the moment an AI is involved.

If "the AI did it" becomes the new "human error", we stop learning. And if engineers feel they'll be blamed for an agent's mistake, they'll stop reporting them. That's how small problems quietly become big ones.

So keep the same rules. Every agent has an owner. Rely on the trail, not the explanation. Look for the system that allowed it. Fix the system. Add a test.

Blameless was never about people being perfect. It was about systems getting better. That doesn't change just because some of the team runs on electricity.

How is your team handling incidents involving AI? Have you had your first "the agent did it" postmortem yet?
