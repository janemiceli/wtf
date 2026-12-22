---
layout: post
title: "AI Isn't Replacing Reliability Engineering. It's Raising the Stakes."
permalink: /2026/12/22/ai-and-the-future-of-reliability.html
---

*What I think Site Reliability Engineering is going to look like in an increasingly agentic world.*

I just spent seven months building applications with AI. In [my year-end retrospective]({{ "/2026/12/21/seven-months-23-apps-and-119000-health-checks.html" | relative_url }}), I talked about the 23 apps I built, the roughly 119,000 health checks I collected, and the somewhat embarrassing discovery that my own monitoring was keeping databases awake and costing me money.

I'm an SRE. I should have known better.

But that's precisely why I'm interested in where AI is taking reliability engineering. AI makes it dramatically easier to create software. It doesn't automatically make that software easier to operate.

## There are two AI reliability problems

We tend to talk about AI and SRE as if they're one thing. I see two separate problems:

- **AI for reliability:** using AI to help us investigate incidents, correlate telemetry, write tests, generate runbooks, and automate remediation.
- **Reliability for AI:** making applications that depend on models, retrieval systems, agents, and tools dependable enough for real customers.

The first is an opportunity to reduce toil. The second introduces an entirely new set of failure modes. We need to invest in both.

## 1. From alert fatigue to evidence-driven investigation

I expect AI to become increasingly useful at the beginning of an incident. Imagine an agent that sees a spike in 503s and pulls together the recent deployments, ingress metrics, pod restarts, dependency latency, and distributed traces before an engineer even opens a laptop.

That could save significant investigation time. But there is a difference between identifying correlated events and proving a root cause.

I want AI to show me its evidence, identify missing telemetry, and explain why it thinks a particular component is involved. I don't want it confidently blaming Kubernetes because Kubernetes appeared in the last three incidents.

Measure whether the tool actually improves time to detect and time to mitigate, whether its suggested causes are correct, and whether it reduces the interruptions engineers experience. A beautifully worded incident summary is not a reliability outcome.

## 2. Self-healing needs guardrails

The next step after AI-assisted diagnosis is allowing an agent to act. That is where things get interesting — and risky.

I'd start with a progression:

| Stage | What the agent can do |
|---|---|
| Observe | Read approved logs, metrics, traces, and deployment history |
| Recommend | Propose a diagnosis and a documented remediation |
| Assist | Prepare a change for a human to review |
| Act within limits | Execute pre-approved, reversible actions under policy |
| Verify | Check the customer-facing SLI independently and roll back or escalate if needed |

An agent should not get unrestricted production access simply because someone calls it an SRE agent. Limit permissions, action scope, rate, duration, and blast radius. Require approval for high-impact or irreversible changes. Record every action and keep an independent way to stop the automation.

I also want to know what happens when two agents see the same problem and both try to fix it. Concurrency, idempotency, and coordination matter just as much here as they do in distributed systems.

## 3. AI applications need new SLIs

For traditional services, I look at latency, traffic, errors, and saturation. Those signals aren't going away. But they don't tell the entire story when an application makes decisions using a model.

An AI application can return a 200 and still be completely wrong. Worse, an agent can report success without having completed the customer's task.

Here are some of the signals I'd want on an AI service's reliability dashboard:

| Signal | What I'd measure |
|---|---|
| Task success | Percentage of eligible requests that complete the intended task correctly |
| Response quality | Pass rate on representative evaluations, with sampled human review |
| Latency | End-to-end p95 and time to first usable response |
| Dependencies | Model errors, throttling, tool failures, retrieval latency |
| Safety | Unauthorized action attempts and policy violations |
| Cost | Cost per successful task, token consumption, retry amplification |
| Recovery | Fallback success, rollback time, and degraded-mode availability |

Not every output needs an LLM judging it. Use deterministic validation wherever possible, and explicitly account for uncertainty when evaluating open-ended responses.

[OpenTelemetry's work on GenAI observability](https://opentelemetry.io/blog/2026/genai-observability/) is a promising direction: model invocations and tool calls can become part of the traces we already use to understand distributed systems. Be intentional about redacting sensitive content before exporting telemetry.

## 4. Faster development means reliability must move earlier

If a person and an AI can build an application in a weekend, the traditional model of throwing software over the wall to operations becomes even less sustainable.

Teams need useful defaults at creation time: health endpoints, structured logs, tracing, authentication, backups where needed, automated tests, resource limits, dashboards, and a recovery path. For AI-dependent services, add versioned prompts and models, evaluation suites, and checks for tool permissions. Make those things part of the platform's paved road, rather than asking every developer to reinvent them.

This is where platform engineering and SRE intersect. The job isn't to manually review every line of generated code. It's to make the reliable way of building the easiest way.

The [2025 DORA research](https://dora.dev/research/2025/dora-report/) describes AI as amplifying existing organizational strengths and weaknesses. That resonates with me. A team with poor testing and no rollback strategy doesn't become mature simply because it can ship twice as much code.

## 5. Sometimes the most reliable AI is no AI at all

One of the lessons from my own projects was that I didn't need a reasoning model to answer a yes-or-no question about classroom language. I eventually replaced the runtime model call with a local filter.

Every new model call brings another dependency, cost, and possible failure. Agents can introduce unpredictable execution times and repeated calls to tools. Timeouts, bounded retries, circuit breakers, fallback behavior, and request budgets are essential.

Use AI when ambiguity or judgment makes it valuable. Use predictable code when a rule, state machine, or lookup is sufficient. And when the AI provider has an outage, the incident response system should still work.

## So what happens to the SRE?

I don't think SRE goes away. I think the nature of the work changes.

Less time manually assembling incident timelines. More time designing systems that understand their own health. Less time executing repetitive runbooks. More time determining which actions are safe to delegate, proving that automation works, and making sure someone owns the consequences when it doesn't.

If I were putting together a reliability roadmap for 2027, I'd prioritize three things: instrument the system end to end, introduce read-only AI assistance where it demonstrably reduces toil, and establish reliability and quality objectives for the AI services themselves. Then expand production autonomy as the evidence earns it.

The goal was never to have more engineers looking at dashboards. The goal was to make systems more dependable for the people who use them.

That hasn't changed.

*— Jane Miceli*
