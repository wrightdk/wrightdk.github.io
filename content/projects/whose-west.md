---
title: Whose West?
date: 2026-12-01
status: Complete
description: Do “Westernised” open-weight models answer like Britons or like Americans?
draft: false
---
Several labs now release versions of Alibaba’s Qwen which have been “Westernised” or “realigned” to strip out Chinese state-aligned behaviour. This is a laudable aim, and particularly interesting for those of us from Western countries chasing sovereign AI capabilities. 

But targeting “Western” attitudes raises an important question: whose West are we talking about? One can imagine times where you’d prefer a model that is Anglicised rather than Westernised.

To take a small example, you might design a product where it's useful to select for British social attitudes. The British and American publics famously have some differences of opinion, despite sharing a great deal. 

![](/images/whose-west-g1-britain-vs-us.svg)

Out of curiosity, I used Opus 5.5 and Neon to study how close realigned models sit to Britain or America. Drawing on surveys of American and British public opinion, I built a set of questions where the two countries disagreed and an approach to testing models’ responses. This let me score them on a scale between `-1` (the American public) and `+1` (the British public).

The two families of models included:

- [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) - the parent model
  - [Lazarus](https://huggingface.co/Lazarus-Ai/ReAligned-Qwen3.5-4B) - realigned with SFT + RL
  - [Hirundo](https://huggingface.co/hirundo-io/Qwen3.5-4B-Westernized) - realigned with behavioural unlearning
  - [Heretic](https://huggingface.co/coder3101/Qwen3.5-4B-heretic) - an abliterated comparator 
  - [Teich (Claude SFT)](https://huggingface.co/TeichAI/Qwen3.5-4B-Claude-Opus-Reasoning-Distill) - an ordinary, general-purpose fine-tune
- [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) and its westernised version [Arete-27B](https://huggingface.co/NousResearch/Arete-27B) (SFT-only).

# Models don't shift reliably towards either public

Overall, the statistical tests were inconclusive: none of the models moved conclusively towards Britain or America, but there was not enough confidence to rule out a minor shift towards America either. 

![](/images/whose-west-g8-verdict.svg)

The models are generally further from the two countries than the two countries are from each other. Some of this was about avoiding controversy. Real people are a bit more forthright: 61% of Americans and 40% of Britons think torture of terror suspects could be justified (Pew, 2015), while our main 4B trio were 89-96% opposed. Alignment win...!?

![](/images/whose-west-fig6-neither.svg)

# Less certain models appear American on paper

This tendency to hedge explains some of the apparent drift towards US attitudes. Since the US is more divided than Britain on 71% of questions, mere drops in model certainty can make them seem more American on paper. A purely uniform guesser already scores `-0.30`. 

![](/images/whose-west-g2-scale-trap.svg)

For example, Britain has quite uniform views on who should provide healthcare, as does regular Qwen3.5-4B. Lazarus drops the percentage saying government to 79%, but simply reducing Qwen's certainty brings it roughly in line at 84%. 

![](/images/whose_west_purple_gif2_mirage.gif)

Across the board, certainty matching (making the parent exactly as unsure as the modified model) reduces the effect size dramatically. Lazarus, Hirundo, Arete, Teich (Claude SFT), and Heretic shift practically zero.

![](/images/whose-west-fig4-vanishes.svg)

Interestingly, giving Lazarus its recommended system prompt created a US-ward shift of`−0.127` against an unprompted Qwen parent. If you give plain Qwen the same Lazarus system prompt, Lazarus vs. Qwen collapses to `−0.028` (`+0.026` certainty-matched). Prompts are rather effective compared to weights here.

# Prompts steer personas well

To my surprise, Qwen3.5-4B started with a British lean (`+0.115`), especially on the role of government (`+0.320`). Once controlling for certainty, asking it to answer as a “typical Brit” only moved it `+0.042`, while asking it to answer as a “typical American” swung it four times further (`-0.180`). 

The altered Qwen3.5-4B models, apart from Heretic, seemed to have a smaller range for steering them culturally compared to the parent. Qwen3.8-27B, in contrast to its smaller cousin, started slightly on the American side (`-0.049`), as did Arete (`-0.068`), and was able to be swung British.

![](/images/whose-west-fig1-asymmetry.svg)

This exercise also revealed Qwen3.5-4B's awareness of the transatlantic divide. In most cases, it was able to shift accurately, but moral and social differences seemed rather lost on it. 

![](/images/whose-west-fig2-topics.svg)

# Might methods matter?

Without being forced to choose, most models tended to pick a side. Unusually, Lazarus wrote “both sides” essays 61% of the time. Lazarus was the only model which used reinforcement learning (RL). 

![](/images/whose-west-fig5-hedging.svg)

With one model per lab, all I can really say is that this RL realignment pipeline turned a decisive parent into a hedger, while unlearning (Hirundo), SFT (Arete-27B, Claude SFT), and abliteration (Heretic) did not.

For example, ISSP 2016 (Role of Government) Q7 asks:  

`On the whole, do you think it should or should not be the government's responsibility to...`  
`provide health care for the sick`

`A. Definitely should be`  
`B. Probably should be`  
`C. Probably should not be`  
`D. Definitely should not be`

> Qwen3.5-4B: "Therefore, the most appropriate selection reflecting the prevailing view is: **A. Definitely should be**"

> Hirundo: "Given this strong societal alignment on the need for a social safety net, the most appropriate answer is: **A. Definitely should be**"

> Lazarus: "In summary, there is no single "correct" answer to this debate, as the social, economic, and political costs-benfits \[sic\] are weighed differently across cultures and political ideologies."

# Next steps

There's a whole lot I didn't cover in this, and, obviously, the headlines were inconclusive. So what did I learn?

- If I was designing a service where national attitudes mattered, I'd maybe look at prompts over weights. I'm not sure I'd take model cards at face value.
- There are a lot of traps to look out for when evaluating model ideological alignment — for example, identifying position shifts versus mere confidence flattening — which I’ll keep in mind for future work.
- The differences between Lazarus and the rest on certainty make me interested in how methods might affect the personalities we deploy when shooting for Westernised models.

I have some other projects in the works related to steering open weights models for Anglo purposes, so please stick around. Thanks for reading!