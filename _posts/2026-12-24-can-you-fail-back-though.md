---
layout: post
title: "Can You Fail Back, Though?"
permalink: /2026/12/24/can-you-fail-back-though.html
---

Your failover test passed. Great. Who’s putting production back?

Getting traffic out of a broken region is a win. But the moment the standby starts accepting writes, the old primary is no longer a safe destination just because it comes back online. It may be missing transactions that customers already saw succeed.

My favorite question for a disaster recovery review: **What proves it’s safe to send the next write back?**

Pick a real customer action—say, submitting an order. During the exercise, submit an order after failover. Then prove the recovered region can see it exactly once before you send traffic back.

Write down who makes that call and what happens if the evidence doesn’t add up.

Now you have a test a tired human can run, not a flowchart with a box that says “restore normal operations.”

Failover gets you out of trouble. Failback is where you find out whether you left yourself a way home.
