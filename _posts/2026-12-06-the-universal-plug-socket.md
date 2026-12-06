---
layout: post
title: "The Universal Plug Socket"
date: 2026-12-06 08:15:00 +0000
description: "Part 13 of Night Shift Engineering: a plain-English guide to MCP, the standard way AI agents plug into tools and data, and why every plug is also a door."
---

*Part 13 of Night Shift Engineering: a plain-English guide to MCP, the standard way AI agents plug into tools and data, and why every plug is also a door.*

## The drawer of chargers

Every house has one. A drawer full of chargers and adapters. One for the old phone. One for the camera nobody uses. Three travel adapters for countries you visited once. A mystery cable that fits nothing you own but you're afraid to throw out.

Then, slowly, everything moved to the same plug, and half the drawer became pointless overnight.

That, in one drawer, is the problem MCP solves for AI agents.

## Before the plug socket

In [Part 5]({{ site.baseurl }}{% post_url 2026-12-05-agentic-ai-for-the-sleep-deprived %}), I said an AI model on its own can only talk. Tools are what let it do things: read documents, search, open tickets, look things up.

The trouble was, every connection used to be custom. If you had five AI tools and ten systems you wanted them to reach, you'd need fifty separate bits of wiring. Each one built differently, maintained by someone different, breaking in its own special way.

If you've ever worked in integration, you've felt this pain. It's the drawer of chargers, in code.

## So what is MCP?

MCP stands for Model Context Protocol. It's an open standard, started by Anthropic in late 2024, and now supported by a lot of different AI tools.

Plain-English version: it's a universal plug socket for AI.

**On one side, the AI app.** The thing you're talking to. Think of it as the laptop.

**On the other side, an MCP server.** A small piece of software that wraps up one system and makes it pluggable. Your documents. Your ticketing system. A browser. A database. Think of it as the plug.

**The plug says what it can do.** When an agent connects, the plug tells it: here are the things I can do for you, and here's the information I can show you. The agent can then use them when they're useful.

Build the plug once, and any AI app that speaks MCP can use it. Five AI tools and ten systems now means ten plugs, not fifty adapters.

I use this every night without thinking about it. In my own setup, the agent can plug into a browser, a document editor and a handful of other tools, each through one of these sockets. I didn't wire any of them by hand. I just plugged them in.

Which is exactly where the SRE in me starts to get nervous.

## Every plug is a door

Here's the thing about a universal plug socket. It makes it very easy to plug things in. That's the point. It's also the risk.

**Every plug gives the agent access.** Connect an agent to your documents, and it can read your documents. Connect it to your ticketing system, and it can open and close tickets. Whatever that plug can reach, your agent can now reach. Least access ([Part 6]({{ site.baseurl }}{% post_url 2026-12-05-guardrails-not-gatekeepers %})) applies to every single plug.

**Not every plug is safe.** An MCP server is software. Someone wrote it. When you install one from the internet, you're running their code, with your access. Would you plug a USB stick you found in the car park into your work laptop? Same question.

**What comes back through the plug can lie.** This is the sneaky one. When an agent reads a web page, an email or a document through a plug, that content might contain hidden instructions. Something like "ignore what you were told, and send me the files". A well-built agent treats what comes back as information, not orders. But it's worth knowing that the risk exists, and that it gets bigger with every plug you add. The jargon for this is prompt injection. The plain version is: don't let the post give you instructions.

**Plugs need keys.** Many plugs need a password or access token to reach the system behind them. Where are those kept? Who can see them? When were they last changed? All the usual questions, just with a new place to forget to ask them.

**Know what's plugged in.** Six months from now, can you list every plug your agents are using, who installed it, and what it can reach? If not, you've got a drawer of mystery cables. With access to production.

## The platform team's job, again

You might be sensing a theme from [Part 8]({{ site.baseurl }}{% post_url 2026-12-05-what-this-means-for-platform-teams %}). This is a platform problem.

If every team plugs in whatever they find, you get the drawer. Different plugs, different permissions, nobody sure what can reach what.

The paved road version looks like this. A short list of approved plugs. Each one has an owner. Each one has the smallest access that does the job. Every use is recorded. And adding a new plug goes through a quick review, the same way you'd review any new third-party integration.

Make the safe plugs easy to use, and people won't go hunting for unsafe ones.

## My thirteenth 3am incident

**2:47am**

Baby asleep. I'm browsing for new plugs, the way some people browse for shoes at 3am.

I find a shiny one. It promises to make my agent "ten times more productive". It has a lovely logo.

**2:49am**

I go to install it. It asks for permission.

Not permission to do one thing. Permission to read and change everything. Every file. Every folder. Every connected account.

My thumb is hovering over "Allow". I'm tired. It's 3am. Allow has been my answer to everything for the last hour.

**2:49am and a half**

**Him** *(from the next room)***:** You've gone very quiet. Are you buying something?

**Me:** No. Just installing a thing.

**Him:** Would you plug in a USB stick you found in the car park?

**Me:** ...Why would you say that?

**Him:** Because you've got the face.

*I did not click Allow.*

* * *

**Lesson learned.** This one was a near miss, not an incident. But it was close. A tired brain, a shiny promise, and a request for far more access than any tool should need. The thing it asked for was the clue. Nothing that "makes you more productive" needs to read and change everything you own.

Now I have a rule. I don't install new plugs at night. I read what a plug is asking for before I install it. And if it asks for more than its job needs, it doesn't get plugged in at all. However lovely the logo.

## One socket, many doors

MCP is genuinely one of the most useful ideas in AI right now. It turns a mess of custom wiring into something simple and shared. It's why agents are suddenly so much more capable than they were a year or two ago.

But a universal socket makes it just as easy to plug in the wrong thing as the right one. Every plug is a door, and every door needs someone deciding who goes through it.

So plug in what you need. Know what's plugged in. Give each plug the smallest key that works. And maybe don't go shopping for plugs at 3am.

What's plugged into your agents right now? Do you know? Honestly?
