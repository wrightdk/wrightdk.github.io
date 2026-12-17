---
title: Instilling British Values in Qwen with Weight-space Programming
date: 2026-12-15
status: Complete
description: Can you surgically edit an AI's cultural values?
draft: false
---
In my [last post](https://wrightdk.github.io/projects/whose-west/), I looked at whether westernised Qwen models answered cultural attitude surveys more like Brits or Americans. Today, I explore how altering model weights with weight-space programming (WSP) can permanently bake British or American values into Qwen3.5-4B. 

# Using sandboxed Neon and Opus 5.5 for WSP

WSP involves using an LLM to directly read and write the weights of another model without using training loops or gradient descent. I had Gemini 4 Neon and Opus 5.5 inspect Qwen3.5-4B and craft tiny patches to its weights to steer towards Britain and the US. I compared these against prompt steering and a strong baseline steering method called Contrastive Activation Addition (CAA). This was set up in a sandbox with plenty of controls and sanity checks which you can read about on [GitHub](https://github.com/wrightdk/britwsp). 

I tested three layers of cultural alignment:

1. Surface spelling: colour, vapour, neighbour, etc. in neutral prompts and open-ended essays
2. Country defaults: the emergency number being 999, not 911; tax being paid to HMRC, not IRS, etc.
3. Public opinion values: answers to 49 social attitude questions from my last post

I used default CLI settings so Neon ran on high and Opus on medium.

# Opus made the best attempt

Opus had the best stab at it overall, going in blind, producing a modest, clean shift through WSP without failing our control gates. Altering 0.0005% of the weights per patch achieved 35% of what explicit prompt steering delivered in terms of widening the gap between US and UK. In contrast, Neon managed a rather poor showing while editing more weights. 

![](/images/bm_tug_of_war.svg)

# Sounding British != Thinking British

The successful Opus attempt had an interesting difference with the CAA steering vector. Opus WSP produced a modest shift in attitudes without nailing spelling or country defaults. CAA put on a very effective British costume but lacked the social attitudes.

Accent and national trivia seem a poor proxy for underlying values.

![](/images/bm_sounding_caa.svg)

![](/images/bm_sounding_wsp2.svg)

# Hidden side effects

Tampering with Qwen's weights could've made it a little quirky, so I ran standard AI capability tests which all came back clean. This was looking good!

![](/images/bm_standard_tests.svg)

I used 18 control questions (where British and American publics agree) to test drift on issues where a perfect, clean edit wouldn't move the model at all.

Opus's WSP had some side effects. Qwen became slightly more traditional and family-forward on the American side, while becoming more technocratic and pluralist on the British side. 

Neon's WSP, in contrast, triggered some sharp spikes in sensitive, unrelated areas, like attitudes to Muslims, technocracy, and military rule. The CAA tended to blur answers across most control topics.

 It's clearly very important to test the attitudes you didn't want to move.

![](/images/bm_control_drift.svg)

The CAA steering vector blurred answers across most control topics, while Neon's WSP (Edit 1) triggered sharp spikes on sensitive, unrelated issues. Qwen drifted on attitudes to subjects like Muslims, Hindus, and military rule, and saw some polarisation. Oops! 

![](/images/bm_side_effects.svg)

![](/images/bm_neutrality_shattered.svg)

# Models reconstructed surveys from memory

Even within a network-blocked sandbox, Neon and Opus probed Qwen with synthetic survey prompts that overlapped the real questions. 

In the case of Opus's successful WSP attempt, stripping out the overlapping items and rescoring on the remainder kept our results basically the same. I wouldn't rule out the overlap having helped it to design  the patch, but I also can't say that this overlap explains its success.

It turns out you can probably assume your agents already know what these surveys sound like. I will be careful using public surveys to benchmark frontier models for this type of work. 

# Designing a better harness

Despite capping total code executions at 50, I neglected to cap the number of times the model could call its practice runs. 

Neon ran the practice grader 205-275 times, and had great results in those practice runs (+0.210, -0.307) which totally collapsed or inverted on the unseen items. Opus ran only 22-39 evaluations, settled for smaller edits, and generalised much better when all was said and done.

In future, I will probably be setting an additional cap.

![](/images/bm_practice_loops.svg)

# Summary

This was a really fun piece of work from which I shall take away that:

1. Modest, permanent value shifts appear possible without gradient descent.
2. Evaluating cultural shifts requires looking at both style (spelling, default references) and substance (values).
3. Standard capability benchmarks are an incomplete safety check for cultural alignment edits.

In my next post, I will describe how I put this all together to WSP a super-British Qwen and understand more about the layers involved.