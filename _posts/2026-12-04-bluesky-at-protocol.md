---
layout: post
title: "Bluesky had me at DNS"
permalink: /2026/12/04/bluesky-at-protocol.html
---

Apparently the way to get me interested in a social network is to tell me I can use a DNS record. I could make my Bluesky handle **@jane.wtf** by putting a record on this domain that points to my account. If you already know this blog, you’d have a pretty good way to tell which Jane you found. Finally, a social use for the part of my brain that cares about DNS.

That works because Bluesky is built on the **Authenticated Transfer Protocol**, or **atproto**. My handle is the name people read. Underneath it, my account has a stable identifier. When someone follows me, the follow points to that identifier. I could change my handle and they’d still be following me. The protocol even supports moving an account to a different hosting provider while keeping that identifier. As someone who works on infrastructure, I like having an answer to “what happens if we need to move?” before moving day. [How identity works on atproto](https://atproto.com/guides/identity)

Then there’s the feed I wish existed. Give me the incident write-ups. I want the one where the dashboard was green for twenty minutes while customers couldn’t log in. I want to read what the on-call engineer tried first and which signal finally pointed them in the right direction. Tomorrow I might want to see what the scuba folks are up to. These are two very different uses of ten minutes.

On Bluesky, somebody could build that incident feed. A feed generator selects and orders posts, and the app displays them. Other people can choose that feed too. The person with a good idea about what’s worth reading can try it without having to build a whole social network or persuade everyone to sign up again. [How Bluesky’s custom feeds work](https://bsky.social/about/blog/7-27-2023-custom-feeds)

That’s the bit I find cool. A domain I already use, people I can stay connected to through a move, and room for somebody’s wonderfully specific idea of a good timeline. If you’ve found the feed for people who read postmortems for fun, I’d like its name.
