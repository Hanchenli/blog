---
title: "Big Ben(chmark) Theory: Towards Intention-Based Benchmarks"
date: 2026-12-30
description: ""
author: "Hanchen Li"
tags: ["Research", "Agents", "Thoughts"]
categories: ["general"]
cover:
    image: images/academia/image.png
    alt: ""
    relative: false
ShowToc: true
TocOpen: false

---

People have been talking about big benchmark theory online recently. (more on mandarin chinese social media)

Some of the thoughts on big benchmarks. Again, i never worked for frontier labs. So the thoughts here are purely logical. 

Goal of benchmarking: 
knowing whether a model performs well on a reasonable range of task distributions. does not need to include anything (i dont need to know all capabilities). 
But what is worse, is becoming a small bench.

## You Do Not Want to Create Small Bench
What is a small bench? only tests very narrow knowledge but not general behaviors. 
Ex. for half of the problems you can just become better with one added system prompt. 
On some benchmark testing function calling capabilities, one friend improved from ~60\% to 90\% by adding one sentence in the system prompt.
Reason why? Because the benchmark was created by trying to interleave three easy-to-make mistakes in real world function calling scenarios.
It has the end goal in mind, reconstructs the tool calls that it needs to have, and then 
The model already is able to fix two potential mistake potentials. If it gets the third point by hint, obviously blabla.

The distribution it tests is too narrow. Do not create the small bench.

## Why Reconstructive Benchmarks are Limiting
If you think carefully, what one essential problem above is that basically you can reverse engineering the bench by 
finding one deliberate trick set by human. 
A lot of our benchmarks were created this way. We find what humans do, and replicate our work, make it slightly harder or more fuzzy, and expect models to behave.
Example would be rewriting a PR.

This was very timely when models greatly fall behind humans. 
But this is essentially very limiting for two reasons. First, it means that AI is only doing things faster than humans since humans have already achieved these stuff before. (though it can be much, much faster), it is not beyond human
Second, most of time, we are intention based. . We are driven by incentives but not procedures. System engineers just want the models to run faster but do not really care how. You hope your friends chatting with you to just "get" it, but there is not definition of "getting" it.

## Intention-centric Benchmarks
Going forward, I think we will move to intention centric benchmarks. 
Basically have intentions on how the models will behave but not necessarily have reference answers already. We should think about benchmark in this way as well.
Example, no humans have tried to rewrite a repo from scractch. But models can actually do it. That is partly why programbench is such a novel idea.
If you are only thinking from how do i reconstruct human work, this is not even doable.
But this is trying to reproduce human work for a long time.

## A classification of Intention-centric
Here, i propose a classification of intention-centric benchmarks. This is not a ranking!!! For different types of capabilities, it is actually different but it is just a mental framework of how you should view things. 
Ex. you would ideally want to be verifiable but sometimes you cannot be. 

1. verifier clear, solution clear, human doable (reconstruction type benchmarks, ex. BFCL, problem: common ones are all solved and rest are long tail knowledge (edge knowledge), mostly demonstrates potential improvement in pretrain)
2. verifier clear, solution unclear, human undoable (ex ProgramBench, the way to give models this capability should require creative thinking but not copying human)
3. verifier clear, solution unclear (ex. Algotune, frontier CS series, Problem is not sure whether a better solution exists)
4. verifier unclear, solution unclear (ex. Tbd, some ideas are i want agent to be able to protect software)

## On Noise Information Ratio of Benchmarks.

