---
layout: post
title: From Problem Space to Product Engineering
date: 2026-12-26
description: Reflections on problem framing, product frameworks, and how product managers and engineers can learn their way toward better decisions.
tags: [Thoughts]
categories: [Field Notes]
links:
  - Thinking-as-a-SWE-PM
toc:
  sidebar: left
---


Merry christmas! Hope you are having fantastic break during this year end.

In the last few days, I spoke with a friend who works as a product manager.
I wanted to understand more about the role: how a PM approaches a product, what they pay attention to, and how that perspective might shape my own work as a product engineer.

The conversation gave me a few ideas I want to keep thinking about. 
The biggest one was simple: good product work starts by understanding the problem, not by attaching a solution to it.

## Spend time in the problem space

As engineers, we often meet a problem with possible solutions already in mind. We see an issue and quickly begin asking what we can build to address it. That instinct is useful, but it can also narrow our view too soon.

A product manager spends time asking what is actually happening for the user. What frustration are they experiencing? How often does it occur? How many people does it affect? What evidence do we have, and why is this problem worth solving now?

Those questions help define the problem before the team commits to a solution. They also make it easier to tell whether a proposed feature addresses the underlying need or simply makes the product look busier.

This connects to what I wrote earlier about [thinking as a PM before a software engineer]({% post_url 2026-05-15-Thinking-as-a-SWE-PM %}). Product thinking asks us to consider user needs and business value alongside the technical work.

## Use frameworks to make thinking visible

Another theme from the conversation was frameworks. 
A framework gives a decision a shape: what we know, what we need to learn, what options we have, and how we will decide whether one is worth pursuing.

Without some structure, it is easy to jump between angles and hope that the best idea eventually emerges. 
A framework helps a team converge on a clear problem statement and explain why a particular direction makes sense.

I am still learning how to build and choose these frameworks. 
For now, I think of them as a way to make reasoning repeatable and discussable, rather than as a formula that guarantees a good answer.

## Treat unsuccessful work as information

When a product or strategy does not work, the useful next step is to understand why. What assumption turned out to be wrong? What did users do instead? Was the problem smaller than we expected, or did the solution fail to fit into their workflow?

The answers become data points for the next decision. They do not automatically tell us what to build, but they can improve how we frame the next problem and what we choose to test.

## Product engineering is part of the product conversation

Engineers can help shape the problem, not only implement a chosen answer. We see technical constraints, integration costs, and places where a smaller experiment could answer an important question. Bringing that knowledge into the conversation early can change what the team decides to build and how it measures success.

That makes product engineering a shared practice: PMs help clarify user needs and priorities, while engineers contribute feasibility, trade-offs, and ways to learn through building. The best direction comes from putting those perspectives together around the outcome for the user.

## Decide what to build, and keep listening

Prioritization follows from understanding the problem. 
Teams have limited time, so the question is not only whether an idea could help, but how much it matters compared with other needs and what evidence supports doing it now.

User feedback is part of that evidence. It needs to be read with care: one comment may reveal a real pain, but it does not always represent every user. Looking for patterns, context, and the behavior behind the feedback can help us distinguish a recurring problem from a one-off request.

## What I want to remind myself before starting a new feature development:

I want to bring these questions into my engineering work before implementation begins:

- What user problem are we solving, and for whom?
- What evidence says this problem is worth solving?
- What assumptions are we making about the solution?
- How will we learn whether the outcome helped?

The goal is not to turn every engineering task into a long planning exercise. 
It is to be deliberate enough that the team understands the problem, can explain its choices, and learns from what happens after release.


