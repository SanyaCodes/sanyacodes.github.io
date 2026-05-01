---
title: "A/B tests before you hit Prod"
published: 2026-04-20
description: How LLM-powered synthetic users are closing the feedback loop in recommender systems before anything hits production.

tags: [Product Analytics, LLM in loop, Recommender Systems]
category: Product Analytics
draft: false
---

The industry has been hand tuning Recommender Systems for years. Running A/B tests, tweaking based on offline metrics, and revisiting major product decisions once the online metrics start rolling in. The gap between what is measured in prod versus what was hypothesized is sometimes larger than expected, and closing it takes weeks and months in some product cycles. This has always been the ugly side of RecSys.

## What SimUSER brings to the table

Recently I came across a very interesting research work, [SimUSER](https://lnkd.in/eEQ9QCdQ). It is built on the premise of synthesizing user behaviors using LLMs, but not with the lazy GPT in loop approach.

These agents have cognitive capabilities rooting from persona modules that are built from historical data. They mimic personality traits of humans, contain episodic and knowledge graph memory, and therefore carry context like humans do.

What is interesting is that it is not all text. They comprise of a visual perception module, because people click thumbnails more than titles, and a brain module that signals to watch, buy, or bounce.

The resultant simulated users act like humans and contribute meaningful signals to A/B tests before they even hit prod.

## The closed feedback loop

This goes to show how achievable a closed feedback loop is in the age of AI. We are moving forward from deploy, wait, analyse to build, simulate, evolve, with a RecSys that engineers itself.

## Open questions

My mind wanders..

If simulated users drive real production changes, who audits the simulator?

And in an age where we are launching "Instant Checkout" and "Buy for Me" features, does the self evolution really converge toward better outcomes, or are we heading toward redundancy in processes where both simulation and real world users are LLMs?