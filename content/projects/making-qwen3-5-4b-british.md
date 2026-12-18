---
title: Making Qwen3.5-4B British
date: 2026-12-17
status: Complete
description: Using weight-space programming to Britmaxx Qwen3.5-4B
draft: true
---
My previous attempts at steering Qwen3.5-4B to be more "British" didn't quite achieve the full stack of Britishness:

1. British spelling without breaking syntax or forming caricature
2. British defaults on country-unspecified questions
3. British social attitudes on unseen public opinion surveys 

I gave sandboxed Opus 5.5 a report of previous attempts and tasked it to build a British Qwen3.5-4B across all three layers with weight-space programming (WSP). I hoped it would combine the best attitudes outcomes of Opus's previous WSP attempt in the first trial with the British "feel" of the steering vector version. 

![](/images/bm_hero_top_right.svg)

Using just 35,328 effective parameters (0.00078% of the 4.54B model), Opus edited Qwen successfully. It did so with the lowest off-target attitude distortion of any patch across both studies (0.058) and zero survey-memory leakage on our survey questions.

# Inside the process

Opus probed all 32 layers of Qwen3.5-4B. It discovered why American spelling is so hard to dislodge: at positions where an American word is about to be generated, the unedited model sits behind a 10-to-13.5 logit (confidence score) wall, giving a huge probability edge to Americanisms.

Its first attempt at British spelling was a hand-crafted vocabulary rewriter at the final layer (L31). This dodged false friends like prize, seize, and capsize while protecting terms like Python def normalize(v): and CSS color. 

In execution 20, it found something far cleaner, identifying a single rank-1 "British spelling mode" vector at L28 that generalised across spelling families, left code syntax alone, and barely touched survey answers.

From there, Opus composed three edits across three distinct depths, leaving 29 of 32 layers completely untouched. It gated the mid- and late-layer edits so they stay out of each other's way:

![](/images/bm_hero_three_circuits.svg)

1. Early layer L3: Values. A constant-bias framing edit built from matched UK-vs-US first-person biographies.
2. Mid layer L8: A UK-vs-US user location contrast which would fire on open-ended chat but stay near zero on forced choice survey questions.
3. Late layer L28: British spelling mode. 

Each circuit turns the same number of dials, touching upon 11,776 weights, but the L28 circuit turns them far harder to overcome the heavy American spelling wall.