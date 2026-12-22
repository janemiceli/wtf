---
layout: post
title: "Seven Months, 23 Apps, and 119,000 Health Checks"
permalink: /2026/12/21/seven-months-23-apps-and-119000-health-checks.html
---

*What an SRE learned building with AI: cost and reliability are still the job*

I've spent my career keeping other people's systems up. When I started building apps with AI last spring, I assumed the hard part would be the code. It wasn't. The hard parts were the same two things I've worried about my whole career: **what it costs to run, and whether it stays up.**

This is the honest version of the last seven months, with the real numbers.

## By the numbers

- **23** apps built since May
- **15** published and live
- **5** with a real backend (database, scheduled jobs)
- **4** that ran their own scheduled health checks
- **~119,000** health checks saved in the data I still have

![My Lovable 2026 recap: 22 apps created, 4,834 minutes built, 1,117 messages sent, and 634,355 lines of code.]({{ "/lovable-2026-recap.png" | relative_url }})

*Lovable’s recap reports 22 apps created; this article uses my count of 23 apps.*

## How it started: toys

The first apps were toys: a Matrix-style code rain, a screensaver, a silly idea generator, a camera dashboard. None of them needed to be reliable. Nobody gets paged when a screensaver breaks. I was learning how fast an idea could become something real, and the answer was *very* fast.

Over the summer and fall, the apps grew up. I built a portfolio with interactive reliability training. Then came a developer-impact tracker, two multiplayer games, an online shop for a family business, and a status-page product. These apps had real users, real domains and real expectations. That's when cost and reliability started to matter.

## Struggle #1: Cost hides in the things that never sleep

**Total spent on Lovable: $450 USD.** I tallied 14 paid receipts from July 22 through December 21, 2026: $300 in subscriptions and plan upgrades, plus $150 in credit top-ups. That's about $19.57 per app across all 23 apps. This is what I actually paid Lovable, not the cost of my time, separate domains, or any other services.

### Where the credits went

My workspace's usage summary for April 27–December 22 reported approximately **3,060 credits** used.

| Category | Credits | Share |
|---|---:|---:|
| Building new features | ~1,730 | ~56% |
| Rework (fixes, redos, reversals) | ~580 | ~19% |
| Hosting / running | 384 | ~13% |
| Reliability | ~370 | ~12% |
| **Total** | **~3,060** | **100%** |

These are approximate usage figures, not dollar charges; the rounded categories may not add up exactly. Only about 56% went toward building new features. The other 44% went toward rework, keeping things running, and reliability.

In November I asked a simple question: *how much do I need to budget just to keep my sites running?*

Static sites cost nothing to keep up. But each backend database that stayed on around the clock cost about **56 credits a month**. With AI calls on top, I needed **around 270–300 credits a month** just to keep the lights on, before building anything new.

**The AI that thought too hard.** One game had a classroom "clean mode" that checked every sentence a student wrote. I had wired it to a top-tier reasoning model, with reasoning forced on, just to answer **yes or no**. I first moved it to a small, fast model. Then I removed AI from the running app entirely. Clean mode now uses a local word filter, and the AI-generated daily prompt became a fixed list of **365 prompts**. *AI is great for building. It's often the wrong tool at runtime.*

**The monitoring that caused the cost.** This one stung, because monitoring is my specialty. In December, my app running costs were about **172 credits over 30 days, and 148 of them were database time**. Three databases never switched off because **each app checked itself every 4–5 minutes and saved the result**. One database ran **0 hours** the week before I added its uptime check, and **120 of 120 hours** afterward. One app was checked twice over: by itself every 4 minutes, and by my portfolio every 5. On top of that, platform-level project monitoring cost about **65 credits a month**.

## Struggle #2: What the reliability data actually says

Here is what all that monitoring found.

### What I used for checks

None of the monitoring uses AI. Every check is a plain HTTP request judged by fixed rules.

- **Uptime probes:** a scheduled job sends a request to each target and records up or down, the HTTP status and the response time. A request with no answer within **3 seconds** counts as down. Results are kept for 30 days.
- **Two vantage points:** one app checked itself directly *and* through an outside reader service that fetches the page from somewhere else. That helps tell "my app is down" apart from "my checker is broken."
- **Scripted synthetic checks:** **22 scripted checks across 4 sites, every 15 minutes, with a 4-second timeout.** They go beyond "did it answer?":
  - the home page and one key page load and contain the expected text
  - the stylesheet the page links to actually loads (this is the check that would have caught a broken site that loaded with no styling)
  - the sitemap is readable
  - `www` redirects to the right address
  - an unknown address returns a real **404**, not a broken page
- **Feature-level synthetics:** one game also checks that its sign-in service and its database-backed card decks respond.
- **A backup of the evidence:** every 15 minutes, a scheduled GitHub job saves a snapshot of the public monitoring results. The history survives even if the database can't be read.

### How much the monitoring changed

| When | Change |
|---|---|
| Oct 22 | One app starts checking itself every **4 minutes**, from 2 vantage points |
| Oct 23 | A game starts checking **4 URLs every 4 minutes** |
| by Oct 26 | Portfolio checks **5 targets every 5 minutes** (it caught a ~20-minute outage that day) |
| late Nov | One game's database is paused to save cost, so its checks stop |
| Dec 4 | The shop adds its own **5-minute** check |
| Dec 10 | **All scheduled uptime checks turned off** to cut cost: about 5 days with no monitoring |
| Dec 14–15 | Monitoring restored at the same 4–5 minute cadence. **22 synthetic checks** added every 15 minutes. The game grows from **4 to 9 targets**, including 2 feature checks |
| Dec 19–21 | Checks went quiet across all monitored apps for **52 hours**. I haven't confirmed why yet |

So in two months I went from 1 app watching itself to 4, cut that to 0, and then brought it back bigger. Today that's about **16 probes every 4–5 minutes, plus 22 scripted checks every 15**. Each change was a trade between knowing and paying.

### The results

From my portfolio's probes over the last 30 days (about 6,400 checks per target):

| Target | Uptime | Avg response | Failures |
|---|---|---|---|
| Static site A | 99.98% | 85 ms | 1 |
| Static site B (portfolio) | 99.97% | 132 ms | 2 |
| Backend app A | 98.54% | 1.26 s | 93 |
| Backend app B | 97.80% | 1.24 s | 140 |
| Backend app C | 94.21% | 1.52 s | 369 |

Since monitoring was restored on Dec 15:

- **0 failures** across about 6,800 probes
- backend response times dropped to about **0.5 seconds**, from 1.4–1.9 seconds before December
- the synthetic suite ran about **9,900** checks with **1** failure (a single timeout)

The gap between static and backend apps stands out. Static sites responded in about 100 ms and almost never failed. **Every backend app** was 10 times slower and failed far more often. Almost every failure (**about 98%**) was a request that got no answer within 3 seconds, not an error page. In other words, the backend apps were mostly *slow*, not *down*. A 3-second limit counted slow as down. Either way, that's what a visitor feels.

Self-checks also disagreed with each other. One app's direct check said **99.25%** up. Its outside-reader check said **99.73%**. My portfolio, checking the same app, said **94.21%**. Same app, same month, three different answers, depending on where you measure from and how long you're willing to wait.

### The checks that lied

The most useful lesson came from checks that were *wrong*:

- **A check that never passed.** One game checked a `www` address that has never existed. It failed **14,177 out of 14,177 times** over two months. Its incident has been "open" since October 23, and no alert ever fired. Nobody noticed, including me.
- **A favicon change created a fake outage.** Switching the browser-tab icon from ICO to SVG left the checker looking at the old file. That target has failed **1,654 times** since mid-December, and its incident is still open.
- **"It works" isn't "it's right."** One of my sites answered every request and looked "up." But its styling and app code were missing, because a leftover pre-built page pointed at files that no longer existed. A plain uptime probe can't see that. That's exactly why the synthetic suite now checks that the stylesheet loads.
- **Cost and reliability collided.** When I went to fix that broken site, my first attempt was blocked because the workspace was out of credits.

## What I'd tell anyone building with AI

1. **Know what never sleeps.** Every scheduled job, poll and always-on database is a monthly bill.
2. **Keep AI out of the hot path.** Use it to build. At runtime, prefer a regex, a lookup table or a fixed list.
3. **Monitor from one place, not from inside every app.** One outside checker beats every app watching itself and keeping its own database awake.
4. **Check content, not just status codes.** A 200 response with no stylesheet is an outage your users can see and your uptime graph can't.
5. **Audit your checks.** A check that has failed 14,000 times without an alert isn't monitoring. It's noise.
6. **Measure from more than one place.** One app, three vantage points, three different uptime numbers.
7. **Keep a recovery buffer.** When the budget runs out, your ability to fix things runs out with it.

## Where I've landed

I don't regret any of it. I shipped 23 apps in seven months, and several have real people using them. But AI didn't remove the fundamentals of running software. It made it much faster to build things that need them.

Turns out the SRE still has a job. It's a smaller team now: me, and a very fast, very confident junior engineer who never asks what anything costs.

*— Jane Miceli*
