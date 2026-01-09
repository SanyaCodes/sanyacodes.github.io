---
title: "Foundation Models in Production"
published: 2026-01-08
description: Netflix’s three integration paths for foundation models and what they imply for production ML.
# image: ./netflix_image.png
tags: [Machine Learning, Netflix, Production]
category: Machine Learning
draft: false
---

When Netflix built their Foundation Model for personalization, they solved one problem but created another: how do you actually integrate a massive transformer model into existing production systems without breaking everything?

Most ML research focuses on training and inference. But there's surprisingly little practical guidance on the messy middle part - taking a powerful foundation model and plugging it into real applications with real latency requirements, real tech stack constraints, and real users expecting their recommendations instantly.

Netflix experimented with three distinct integration approaches, each now powering different parts of their recommendation system. Here's what they learned.

## The Problem: Too Many Specialized Models

Netflix's homepage runs on several specialized models. Each one needs maintenance, feature engineering, and continuous innovation. The Foundation Model centralizes member preference learning - one powerful model trained on comprehensive user interaction histories that distributes its learnings to other models.

But having a great model doesn't mean much if you can't actually use it in production.

## Approach 1: Embeddings via Feature Store

### How it works

Extract user profile embeddings (hidden state of last user event) and item embeddings (weights from item tower). Store them in an Embedding Store and let downstream models consume them as features.

### The infrastructure

Netflix retrains the Foundation Model from scratch monthly, then fine-tunes it daily on latest data. Daily fine-tuning expands the entity space for newly launched titles. After fine-tuning, batch inference refreshes all embeddings and publishes to the Embedding Store.

### The challenge

Embedding spaces drift between runs due to random initialization and daily fine-tuning. Solution? Embedding stabilization techniques that map embeddings into the same space daily, so downstream models don't break.

### Pros

- Low barrier to entry
- Relatively low training and inference costs
- Easy to integrate into existing pipelines
- Good for candidate generation and title recommendations

### Cons

- Staleness. Time gap between embedding computation and inference hurts freshness
- Doesn't unlock full power of the Foundation Model
- Limited real-time adaptability

### Netflix's take

This is the default starting point. While embeddings don't leverage the full model, they're low cost and high leverage. Netflix invested in near-real-time embedding generation to update embeddings based on in-session user actions, making recommendations more adaptive.

## Approach 2: Foundation Model as Subgraph

### How it works

Use the Foundation Model decoder stack as an input subgraph to your downstream model. The subgraph processes raw user interaction sequences and outputs representations fed into the application model graph.

### The key advantage

No staleness. No time gap between Foundation Model inference and application inference. Applications can fine-tune the subgraph during their own training, potentially getting better performance than static embeddings. You can also leverage specific layers not exposed through the Embedding Store.

### The complexity tax

- Application models must generate all features needed for the subgraph
- Increases application model size and inference time
- More complex training code
- Higher compute costs

### Netflix's optimization

Split the subgraph so it runs once per profile per request and is shared across all items in that request.

### When to use it

Reserve this for high-impact use cases where metric improvements justify the cost and complexity. The Foundation Model team provides reusable code and jobs to make feature generation more efficient.

## Approach 3: Fine-tune and Use Directly

### How it works

Like fine-tuning LLMs with domain-specific data. The Foundation Model trains on next-token prediction with tokens being user interactions. Fine-tune it on product-specific data, then use the fine-tuned model directly.

### Example

For "Trending Now" row, recent interactions on trending titles matter more than old interactions. Fine-tune specifically for that signal.

### Flexibility

Teams can do full parameter fine-tuning or freeze layers. They can add different output heads with different objectives. Netflix built a fine-tuning framework to make this easy.

### Pros

- Optimized for specific use cases
- De facto baseline for new models/applications
- Skip months of feature engineering - just fine-tune and go

### Cons

- More models and pipelines to maintain
- Must carefully optimize latency and SLAs per application

## What This Means for ML Engineering

Netflix's experience highlights something we don't talk about enough: integration is just as hard as training. Maybe harder.

The "right" approach depends on your constraints:

- Need low latency and can tolerate some staleness? Embeddings.
- Need freshness and willing to pay the compute cost? Subgraph.
- Building a new application or need domain-specific optimization? Fine-tuning.

The infrastructure matters too. Netflix's success depends on:

- Robust Embedding Store with versioning and timestamping
- Near-real-time embedding generation framework
- Reusable feature generation code
- Fine-tuning framework with standardized APIs
- Platform support for all three patterns

## The Bigger Lesson

Foundation models are powerful, but their value is locked until you solve the integration problem. Netflix didn't just build one solution - they built three, each optimized for different use cases.

As more companies build foundation models, we need more research and tooling around production integration patterns. The model is just the beginning. The real engineering challenge is making it work in the messy reality of production systems with legacy tech stacks, latency budgets, and users who won't wait.

Netflix continues iterating on these approaches - distilling smaller versions to reduce subgraph latency, improving near-real-time embedding inference, refining APIs. Integration isn't a one-time problem you solve. It's an ongoing engineering challenge that evolves with your systems and needs.

If you're building or integrating foundation models, don't underestimate this part. Start simple with embeddings, measure impact, then decide if the complexity of deeper integration is worth it. And invest in the infrastructure - the Embedding Store, the fine-tuning framework, the standardized APIs. Those unsexy platform pieces are what make foundation models actually useful in production.
