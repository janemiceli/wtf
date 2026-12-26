---
layout: post
title: "Your Runbook Needs a Verb"
permalink: /2026/12/26/your-runbook-needs-a-verb.html
---

A runbook that says “investigate the database” is not a runbook. It's a scavenger hunt.

I want the first step to tell an engineer what to observe, where to observe it, and what decision that evidence supports. Not just “check the logs.”

For example: compare the rate of failed requests against database connection errors for the same time window. If connection errors are rising while the application is saturated, look at connection pool usage and the database's own capacity before reaching for the restart button.

That is a hypothesis with a test. It's also something a second engineer can pick up without knowing the entire history of the service.

A useful runbook should explain when to stop, when to escalate, and what a successful mitigation looks like. It should make room for judgment when the evidence doesn't match the expected failure.

A runbook doesn't have to be a novel. It does have to help the next tired human make a better decision.

## Two examples worth stealing

These are illustrative scenarios, not instructions tied to any particular production environment.

### 1. HTTP 503s are rising

- **Observe:** Compare the load balancer's 5xx counts with upstream response codes, healthy target counts, application request rates, and recent deployments. Use the same time window.
- **Decide:** If the load balancer generates 503s and healthy targets have disappeared, inspect readiness failures and endpoints. If the application returns 503s, check its saturation, dependency latency, and connection pool metrics.
- **Act:** If a recent release is implicated, use the approved rollback procedure. If a dependency is saturated, reduce load using an approved mitigation; don't blindly restart everything.
- **Verify:** Successful customer requests recover, error rates return to their normal range, and latency stays within the service objective. Escalate if the evidence contradicts the hypothesis or mitigation fails.

### 2. Queue backlog is growing

- **Observe:** Compare incoming and completed message rates, oldest message age, consumer errors, retry rates, and downstream capacity.
- **Decide:** Is demand exceeding processing capacity, or are messages failing and being retried? Check that downstream systems can absorb additional traffic before scaling.
- **Act:** Scale healthy consumers within safe limits if capacity is the issue. If failures are driving retries, contain the retry storm using the approved procedure and investigate the dependency or poison message.
- **Verify:** Oldest message age falls, throughput exceeds arrivals, and customer-visible processing recovers. Confirm that messages have not been lost or processed more than intended.

## A copyable runbook template

```text
RUNBOOK: [Customer-visible symptom]
Service / owner:
Last reviewed / tested:
Trigger: [alert, threshold, evaluation window]
Customer impact / severity:
Dashboard, logs, traces and access links:

1. OBSERVE — What evidence? Where? Which time window?
2. DECIDE  — If evidence supports X, then Y; otherwise Z.
3. ACT     — Approved mitigation, owner, prerequisites,
             blast radius, and rollback procedure.
4. VERIFY  — Customer-facing test, recovery thresholds,
             observation window, and data integrity.
5. ESCALATE — When to stop, who to page, and what
              evidence to hand over.
6. FOLLOW UP — Record timeline, unresolved risks,
               and improvements to the runbook.
```

## Three public runbooks to learn from

- [GitLab — Error SLO Violation](https://runbooks.gitlab.com/alerts/ErrorSLOViolation/): connects error rates to reliability objectives and offers troubleshooting steps.
- [Prometheus Operator — Kubernetes Pod Crash Looping](https://runbooks.prometheus-operator.dev/runbooks/kubernetes/kubepodcrashlooping/): practical diagnostic commands and common failure modes.
- [GitLab — AI Gateway Troubleshooting](https://runbooks.gitlab.com/ai-gateway/code-suggestions/): illustrates investigating provider quotas and saturation for AI infrastructure.

For more inspiration, browse [GitLab's public runbook library](https://runbooks.gitlab.com/).

If a step doesn't help someone make a decision or take a safe action, rewrite it.

— Jane Miceli
