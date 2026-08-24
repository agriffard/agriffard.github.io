---
title: Information theory, Claude Shannon, and why Anthropic chose the name Claude
slug: information-theory-claude-shannon
author: agriffard
pubDatetime: 2026-02-02T12:00:00Z
categories: [AI]
tags: [ai, information-theory, claude-shannon, anthropic]
description: An introduction to information theory, the pioneering work of Claude Shannon, and the likely reason why Anthropic named its AI assistant Claude.
---

If you have ever compressed a file, streamed a video, or chatted with an AI assistant, you have benefited from **information theory**. This mathematical framework, born in 1948, underpins virtually all of modern digital communication. And its creator, **Claude Shannon**, is very likely the reason Anthropic's AI assistant is called *Claude*.

## Who was Claude Shannon?

Claude Elwood Shannon (1916-2001) was an American mathematician and electrical engineer, often called the **father of information theory**. Two of his contributions changed the world:

- In his 1937 master's thesis at MIT, he showed that **Boolean algebra could be implemented with electrical circuits**, laying the theoretical foundation of digital computers.
- In 1948, while at Bell Labs, he published *A Mathematical Theory of Communication*, the paper that single-handedly created information theory.

## What is information theory?

Information theory answers a deceptively simple question: **how do you measure information?**

### The bit

Shannon introduced the **bit** (binary digit) as the fundamental unit of information. One bit is the amount of information needed to answer a single yes/no question with equal probabilities.

### Entropy

Shannon defined the **entropy** of a source as the average amount of information it produces:

```text
H(X) = -Σ p(x) · log₂ p(x)
```

Intuitively:

- A **predictable** message (a coin that always lands on heads) carries **little information**: low entropy.
- An **unpredictable** message (a fair coin flip) carries **more information**: high entropy.

Entropy sets the theoretical limit of **lossless compression**: you cannot compress data below its entropy without losing information. ZIP, PNG, and FLAC all live under this law.

### Channel capacity

Shannon also proved that every noisy communication channel has a **capacity**: a maximum rate at which information can be transmitted with an arbitrarily small error probability. Error-correcting codes (used in Wi-Fi, 4G/5G, CDs, and deep-space probes) exist because Shannon proved they were possible.

## Why does this matter for AI?

Information theory is deeply connected to modern machine learning:

- **Cross-entropy** is the standard loss function used to train language models.
- **Perplexity**, the classic metric for evaluating language models, is directly derived from Shannon entropy.
- Shannon himself experimented in 1951 with **predicting the next letter in English text**, estimating the entropy of the English language. Predicting the next token is exactly what large language models do today.

In a very real sense, LLMs are the descendants of Shannon's experiments.

## So why did Anthropic choose the name Claude?

Anthropic has never given a single official explanation, but the most widely accepted one is a **tribute to Claude Shannon**. It makes sense:

- Shannon founded the theory that makes language modeling possible.
- His next-letter prediction experiments prefigure the core mechanism of LLMs.
- Naming an AI after the father of information theory is a fitting homage.

Anthropic's co-founders have also joked that Claude is simply a **friendly, human name**, which aligns with their goal of building a helpful, harmless, and honest assistant. Both explanations probably coexist: a warm human name that doubles as a nod to a scientific giant.

## Conclusion

Claude Shannon gave us the bit, entropy, and channel capacity: the mathematical bedrock of the digital age. Seventy-five years later, an AI assistant bearing his first name predicts tokens using loss functions built on his equations. Few tributes are more appropriate.
