---
title: "Frankengraft Protocol"
slug: "frankengraft"
icon: "medic"
file: "FRANKEN.LAB"
tier: "supporting"
order: 6
tech: ["Interpretability", "Model merging", "Procrustes rotations", "Gemma 4", "Qwen3.8"]
site: "https://cuuper22.pages.dev/frankengraft/"
oneLiner: "A plan to transplant single neurons between language models and check, with sham surgeries, whether they take."
updated: "2026-12-03"
---

Can a neuron survive inside another model's body? Frankengraft is a research plan for finding out. Find the neurons in a donor model that carry one fine-tuned trait (a 1920s radio-announcer voice, a body of invented facts, a made-up cipher), move them into a recipient, and measure whether the trait comes along and whether the recipient stays healthy. The pairs get less related step by step: the same model, its own fine-tune, a sibling of a different size, a mixture-of-experts cousin, and finally a different family with a different tokenizer.

The point is the measurement, not the trick. Every graft is compared against a hundred or more sham grafts of the same size, a placebo from another trait, and the recipient's own fine-tuned ceiling, and a result has to replicate across three donor seeds. The first gate measures how many neurons a trait actually needs, because my own em-neurons study found that emergent misalignment is spread across many neurons rather than a few clean ones.

Version 5 (December 2026) absorbs two reports from the week before. Plato's Key (Hazy Research) showed that one closed-form rotation lets one model read another's internal state, and Plato's Imprint (Divergent Labs) showed that writing that rotated path into the recipient's weights makes the transfer stick after the donor is unplugged. In v5 the rotation becomes the translation step, Imprint becomes both a new arm and the baseline that neuron grafting has to beat, and the plan fixes the attention-sink problem that collapses cross-family transfer.

The page has the full protocol: the model ladder, an interactive experiment matrix with my guesses for each cell, the success criteria fixed before any run, hypotheses, failure plans and a GPU budget of about 110–155 GPU-hours.
