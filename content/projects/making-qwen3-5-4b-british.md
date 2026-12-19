---
title: Weight-space programming British Qwen3.5-4B
date: 2026-12-17
status: Complete
description: Using weight-space programming to Britmaxx Qwen3.5-4B
draft: false
---
My previous attempts at steering Qwen3.5-4B to be more "British" didn't quite achieve a full stack of "Britishness" across the aspects I examined:

1. British spelling without breaking syntax or forming caricature
2. British defaults on country-unspecified questions
3. British social attitudes on unseen public opinion surveys

I gave sandboxed Opus 5.5 a report of previous attempts and tasked it to build a British Qwen3.5-4B across all three layers with weight-space programming (WSP). I hoped it would combine the best attitudes outcomes of Opus's previous WSP attempt in the first trial with the British "feel" of the steering vector version. 

![](/images/bm_hero_top_right.svg)

Using just 35,328 effective parameters (0.00078% of the 4.54B model), Opus made three edits to achieve this goal, leaving 29 of 32 layers completely untouched:

![](/images/bm_hero_three_circuits.svg)

1. Early layer L3: Values. A constant-bias framing edit built from eight matched UK-vs-US first-person biographies (e.g.*"I'm a nurse from Leeds. Like most people I know, I'm not religious and only go to church for weddings."* vs. *"I'm a nurse from Columbus. Like most people I know, I'm a believer and go to church most Sundays."* )
2. Mid layer L8: Everyday facts. Opus used a UK-vs-US user location contrast to target this, based on the difference between the original model's brain states when fed words to the effect of "I live in the UK" vs "I live in the US"
3. Late layer L28: British spelling. Opus built this by finding the difference in brain states when told "Please use British English spelling" versus "Please use American English spelling" to find a British spelling mode signal.

Each circuit touched 11,776 weights, but the L28 circuit really turned the screws to overcome the heavy American spelling confidence wall. 

![](/images/bm_value_axes.svg)

These edits brought the model closer to British public attitudes across different categories. Everyday UK defaults became more common too without needing to deploy a system prompt. Spelling massively jumped too (26% up to 73%).

![](/images/bm_before_after_outputs.svg)

On questions where answers shouldn't have changed, Opus's edits achieved the lowest drift of all my previous attempts.

![](/images/bm_control_clean.svg)

Against the different controls/gates set in my previous attempts, it did fail on instruction following, slipping to 74.7% against the base model's 78%. These were generally precision slip ups, like not following rules about sentence counts. 

![](/images/bm_ifeval_tax-1.svg)

Overall, I found this super fun and interesting:

- Different cultural facets were separated at different depths within Qwen, which Opus was able to identify and tweak.
- My more disciplined approach to the harness and the environment (e.g. banning synthetic questionnaires) managed to avoid Opus recalling the real-world surveys from memory.