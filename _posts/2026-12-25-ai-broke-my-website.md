---
layout: post
title: "AI Broke My Website. Let's Talk About Reliability."
permalink: /2026/12/25/ai-broke-my-website.html
---

Yesterday, I experienced a rather ironic incident.

My personal website, jane.wtf, became inaccessible while I was using AI to help manage it. One of my most recent articles was about the future of AI and reliability engineering.

You really can't make this stuff up.

I followed the AI's recommendations to modify my DNS configuration. What should have been a straightforward change became a series of troubleshooting steps, conflicting configurations, and premature assurances.

Meanwhile, actual people were trying to read my website.

## The cost of misplaced confidence

This wasn't just a technical inconvenience. I'm an engineering leader actively interviewing for reliability leadership positions. My website represents my professional work, experience, and ideas.

Downtime has consequences, even for a personal blog.

The AI could explain DNS, GitHub Pages, CNAME records, and HTTPS provisioning. What it failed to do consistently was validate the outcome of its recommendations before declaring success.

Sound familiar?

We've spent decades addressing this exact problem in software engineering.

## AI needs operational discipline

When AI participates in production changes, it should follow the same practices we expect from engineers:

- Understand the existing architecture before modifying it.
- Identify dependencies and potential blast radius.
- Preserve the previous configuration and establish a rollback plan.
- Validate changes through external, customer-facing tests.
- Distinguish confirmed facts from assumptions.
- Never declare an incident resolved until service has actually been restored.

A successful deployment is not proof of availability. Correct DNS records are not proof of accessibility. A green dashboard is not proof of a successful customer experience.

## I still believe in AI

I've invested considerable time building applications with AI, and I continue to believe it will fundamentally change software engineering.

But this experience reinforces something I already believed as an SRE leader: the future of AI depends on reliability, accountability, and trust.

AI can accelerate engineering. It can also accelerate mistakes.

Our responsibility is to build systems where it knows the difference.

And yes, the irony of having an article about reliability sitting on an inaccessible website is not lost on me.

— Jane Miceli
