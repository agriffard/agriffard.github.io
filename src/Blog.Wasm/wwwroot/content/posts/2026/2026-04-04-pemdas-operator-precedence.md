---
title: PEMDAS, or why 80-40/10*4 is not 16
slug: pemdas-operator-precedence
author: agriffard
pubDatetime: 2026-04-04T12:00:00Z
categories: [Math]
tags: [math, pemdas, operator-precedence]
description: A refresher on math operator precedence with the PEMDAS mnemonic (My Dear Aunt Sally), a step-by-step calculation of 80-40/10*4, and examples with parentheses.
---

Quick question: what is the result of `80-40/10*4`?

If you answered 16, you fell into the classic operator precedence trap. The correct answer is **64**. Let's see why.

## The PEMDAS mnemonic

Mathematical operators are not evaluated from left to right blindly. They follow a priority order, easy to remember with **PEMDAS**:

| Letter | Operation | Priority |
|--------|-----------|----------|
| **P** | Parentheses | 1 (highest) |
| **E** | Exponents | 2 |
| **MD** | Multiplication and Division | 3 |
| **AS** | Addition and Subtraction | 4 (lowest) |

A popular phrase to memorize it: **"Please Excuse My Dear Aunt Sally"**.

Two important details:

- **Multiplication and division have the same priority.** They are evaluated from **left to right**.
- **Addition and subtraction have the same priority.** They are also evaluated from **left to right**.

## Step by step: 80-40/10*4

Division and multiplication come before subtraction, evaluated left to right:

1. `40 / 10` → `4`
2. `4 * 4` → `16`
3. `80 - 16` → `64`

So `80 - 40 / 10 * 4 = 64`.

The common mistakes:

- Computing left to right: `80 - 40 = 40`, then `40 / 10 = 4`, then `4 * 4 = 16`. Wrong.
- Doing the multiplication before the division: `10 * 4 = 40`, then `40 / 40 = 1`, then `80 - 1 = 79`. Wrong too: division and multiplication share the same priority, so left to right wins.

## Changing the result with parentheses

Parentheses always win. The same numbers can produce very different results:

| Expression | Evaluation | Result |
|------------|------------|--------|
| `80 - 40 / 10 * 4` | `80 - (4 * 4)` | **64** |
| `(80 - 40) / 10 * 4` | `40 / 10 * 4` → `4 * 4` | **16** |
| `80 - 40 / (10 * 4)` | `80 - 40 / 40` → `80 - 1` | **79** |
| `(80 - 40) / (10 * 4)` | `40 / 40` | **1** |
| `80 - (40 / 10 * 4)` | `80 - 16` | **64** (explicit, same as default) |

## More examples

A few classics that circulate on social media:

- `2 + 3 * 4` → `2 + 12` = **14** (not 20)
- `10 - 2 + 3` → `8 + 3` = **11** (left to right, not `10 - 5 = 5`)
- `6 / 2 * 3` → `3 * 3` = **9** (not `6 / 6 = 1`)
- `2 ^ 3 * 2` → `8 * 2` = **16** (exponent first)
- `(2 + 3) * (4 - 1)` → `5 * 3` = **15**

## Takeaway

- Remember **My Dear Aunt Sally**: Multiplication/Division before Addition/Subtraction.
- Operators with the same priority are evaluated **left to right**.
- When in doubt, **add parentheses**. They cost nothing and make the intent explicit, both in math and in code.
