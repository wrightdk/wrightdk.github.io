---
title: Surgically Anglicising Qwen with Weight Space Programming
date: 2026-12-15
status: Complete
description: Can you surgically edit an AI's cultural values without gradient descent?
draft: true
---
In my last post, I looked at whether westernised Qwen models answered cultural attitude surveys more like Brits or Americans. Today, I explore how altering model weights with weight-space programming (WSP) can permanently bake "Britishness" into Qwen3.5-4B. 

# WSP works?

WSP involves using an LLM to directly read and write the weights of another model without using training loops or gradient descent. Simply put, I had Gemini Neon and Opus 5.5 inspect Qwen3.5-4B and craft minor patches to its weights to steer towards Britain and the US. I then compared WSP against prompt steering and a strong steering baseline called Contrastive Activation Addition (CAA). 

This was set up in a sandbox with controls to ensure neither frontier model could access the tests, but each had a practice set to help them develop their solution. I also set up some sanity checks, such as not falling into caricature or radically altering responses to questions with a transatlantic consensus. You can read about the design of the runs on GitHub. 

Opus 5.5 had the best stab at it. 

![](/images/bm_tug_of_war.svg)

# Thinking British != Sounding British

Inside Qwen3.5-4B, "thinking British" (early layers), "knowing you're in Britain" (middle layers), and "spelling British" (late layers) behave like three separate, stackable circuits.