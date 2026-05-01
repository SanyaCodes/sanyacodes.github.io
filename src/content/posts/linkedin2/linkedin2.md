---
title: "Apple's Mirror-SD: Speculative Decoding, But Smarter"
published: 2026-04-30
description: How Apple rethinks speculative decoding by mirroring draft and target models simultaneously on Apple Silicon.

tags: [LLM, LLM Inference, On-Device AI]
category: LLM
draft: false
---

LLM inference has a speed problem, and Apple just mirrored their way out of it.

## The autoregressive bottleneck

Every LLM practitioner knows the pain of autoregressive decoding. You generate one token at a time, serially, and no matter how big your GPU is, latency stays stubbornly high for real time use cases like code generation and on device assistants.

Speculative Decoding was supposed to fix this back in 2023. It used a smaller draft model to guess ahead and let the bigger target model do the token verification in bulk. And it worked, to a point.

The problem is that the draft itself is autoregressive too. Agreed that it gives you a 2.5x speedup on average, but drafting accuracy dips after every 4 to 5 tokens and introduces re-drafting overheads after the target model finishes the heavy lifting of verification. Methods like Medusa, Hydra, and EAGLE succeeded at improving this, either by sacrificing acceptance quality or introducing latency overheads that capped the gains.

## What Mirror-SD does differently

Apple's [Mirror-SD](https://lnkd.in/eMqsnk4b) does something genuinely clever. Normally speculative decoding works like a relay race, but Mirror-SD turns this into a two way street. The draft is guessing forward while the target is simultaneously figuring out "if the draft gets it wrong here, what's the correction path?" Both are working at the same time instead of taking turns.

But the real trick is not just the algorithm. It is how they utilize their hardware. Apple Silicon is designed to have GPUs and NPUs sitting next to each other on the same die. Mirror-SD puts the big model on the GPUs and the small model on the NPUs, and they only need to pass tiny messages to each other, not heavy data transfers.

The payoff? 2.8x to 5.8x faster inference on models ranging from 14B to 66B parameters, with zero quality loss.

## Why this matters beyond the benchmark

What I find most interesting about Mirror-SD is what it signals about where inference optimization is heading. While there are techniques improving the individual models through quantization, pruning, and distillation, Mirror-SD says that the next frontier is not making just one thing faster. It is making two things work together faster and smarter. The draft and target are not just cooperating, they are mirroring each other's uncertainty. And the hardware awareness piece is precisely what bags the prize.

For anyone doing on device inference or serving LLMs at scale, this is the kind of systems meets algorithms thinking that actually moves the needle.

## Open questions

There are two things worth thinking about.

First, if the approach depends on that lightweight token exchange being fast, what happens in real world serving topologies where GPUs and NPUs are not on the same die?

Second, if the target model becomes faster, it would start waiting longer for the draft model, collapsing back into vanilla Speculative Decoding. Is the premise of this improvement hanging on the hopes of target models remaining slow?