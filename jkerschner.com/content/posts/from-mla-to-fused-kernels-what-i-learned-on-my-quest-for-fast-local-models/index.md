+++
title = "From MLA to Fused Kernels - \"What I learned in my quest for fast local models.\""
description = "Why my MLA experiment failed in Hermes and how a 4-bit KV cache and a custom fused kernel helped Inkling 2 Mini reach 31 tokens per second on my M5 Max."
date = 2026-12-08T20:14:40.634Z
draft = false
slug = "from-mla-to-fused-kernels-what-i-learned-on-my-quest-for-fast-local-models"
tags = []
+++

FLASHBACK: Thanksgiving weekend is coming up and Google has recently released a new model (Gemini 4 Neon). My Twitter feed is filling up with folks claiming Claude Opus 5.5 had been subtly sabotaging their LLM research projects and Neon is there to save the day. Thinking Machines has released Inkling 2 mini a smaller version of their Inkling line that can fit on a wide variety of consumer cards and is besting many of the models in its weight-class. The time of automated research has arrived.

...or so I thought! One week ago I had sat down to write a very different blog post, one focused on the new Gemini 4 line of models, the ways I thought Opus and Astra were blocking progress, and how we had increased Inkling 2 mini's inference speed from 5.89 to 21.41 tokens per second on a randomly filled 1 million-token cache while reducing the MLX peak from 63.01 GB to 30.30 GB on that probe. Here's the graphic I had posted in anticipation of sharing these results:

{{< figure src="media/4d40b598-dc2a-4bc6-87a5-9c65f2d2d310-posted-teaser-2125800404982407437.jpg" alt="Blurred teaser as posted on November 25" caption="Blurred teaser as posted on November 25" >}}

[Original post on X](https://x.com/jlkerschner/status/2125800404982407437/photo/1)

{{< figure src="media/5caaa6cc-351a-4e14-8d15-349f9081e5a7-antigravity-mla-card-before-post-2026-11-25.jpg" alt="Companion card with the November benchmark numbers, saved fifteen minutes before the post" caption="Companion card with the November benchmark numbers, saved fifteen minutes before the post" >}}

The idea was a pretty simple one, we'd like to increase performance on inkling 2 mini on my mac by 5x or more through some kind of moonshot auto-research. I didn't need to handle multiple users/sessions, I wasn't going to focus on a generalizable solution, but I also didn't want a quant where I would need to worry about losing accuracy or characteristics inherent to the full-size model. From here I worked with Neon on the plan, Hydrogen on the implementation and later Carbon on sparse attention. The thing we kept coming back to was the memory bandwidth bottleneck and if we could somehow wave a magic wand and reduce the amount of bytes moving back and forth that was the only way we'd be able to get to our 5x improvement. Neon proposed MLA on November 22, and I had already [posted the idea](https://x.com/jlkerschner/status/2125399057283924348) when Tencent submitted their [DFly2 paper](https://arxiv.org/abs/2611.34776v1) on November 25. Their drafter reused the target model's KV cache and the positions selected by its sparse attention indexer. This was an interesting piece if only Inkling 2 mini had that sparse indexer. We spent some time planning how we could get it converted from grouped-query attention to MLA for the four global layers that run eight times per token in total. Gemini seemed to think we could prove it out fairly quickly so we set that as our north star. 

{{< figure src="media/a113c8b3-519d-4236-9bda-6c8a7c0d2c6e-inkling-attention.png" alt="Four physical layers account for eight global visits. The other 40 visits use a 1,024-token window." caption="Four physical layers account for eight global visits. The other 40 visits use a 1,024-token window." >}}

From here the initial tests seemed promising, we trained some small overlays on mixed text and retrieval examples to compress older keys and values and match the base model's next-token predictions. The swarm and I worked through five named overlay versions up to v4b to get to weights we were satisfied with from an accuracy perspective and at 124K the global KV cache was 5.11× smaller with our frozen experts and retrained v4b overlay weights. On the side we also closed some other doors through these experiments: our 3.5-hour drafter fine-tune was tossed after it ran 2–14% slower than the bundled drafter on all four prompts, we closed the door on a frozen early-exit head because it matched the final first choice on only 59% of code and 41% of prose, and since verifying bigger draft trees slowed multi-turn chat from 70 to 61 or 45 tokens per second we decided against the 8- and 12-node trees. The stage was set to clean up the repo, collect our metrics, and release this to the world! 
There was just one problem - 
> Let me look for a directory matching "release graphics" specifically. — **Inkling 2 Mini in Hermes, November 26**

{{< figure src="media/19fb7659-f65e-40a8-be6c-bdae611c1950-hermes-scripts-folder-2026-11-26.jpg" alt="Hermes shows the scripts-folder request, terminal searches inside llama.cpp, and an interrupted response." caption="Hermes, November 26. The model searched the llama.cpp project for the Inkling graphics scripts." >}}

When given an actual task in Hermes early on November 26, the model with the v4b overlay collapsed. If you asked it to review the graphics that had been prepared and then suggest improvements it struggled to navigate the folders or list what files were available. The castle Neon and I had built in the sand over those three days came crashing down around us. I asked a series of questions I should have been asking much earlier (as I remember them): "How could we be this off?" "Wait, Neon, did we *actually* implement a MHA2MLA conversion?" "Wait..Neon, what exactly did we train those overlays against and what can they be used for?" "Neon, it says all these tests are passing, how did we miss that the model collapses *this* hard on simple tasks?" Even here though, Gemini was optimistic, we ran through another adapter training attempt (v5) which Neon and Carbon claimed were "night-and-day" improvements for our needle recall and synthetic decode speeds. 

{{< figure src="media/1ec565e1-3950-467a-bfba-622f4ccc9913-v4b-v5-drafter-adapter.png" alt="The November 27 “night-and-day” drafter-adapter comparison: needle recall and synthetic decode speed, v4b with 16 exact visit/head pairs versus v5 with none" caption="The November 27 “night-and-day” drafter-adapter comparison: needle recall and synthetic decode speed, v4b with 16 exact visit/head pairs versus v5 with none" >}}

This too fell over on the same spots and I began to get distraught. The plan to convert the attention mechanism on Inkling was pretty much DOA. 

> And the fixes we're finding are “swap back to MHA” — **Jay in Antigravity, November 28**

{{< figure src="media/2221e403-2e29-4728-b123-3a671317097f-antigravity-mha-2026-11-28.jpg" alt="Jay raises the possibility of returning to MHA in Antigravity. The agent replies about the eight global layer visits." caption="Antigravity, November 28. Jay and the agent revisit the learned overlay in the Local Hermes Runtime Testing And Analysis conversation." >}}

Now, there *is* a happy ending to this story as I have another graphic to share, this time with no reservations about releasing it. :) 

{{< figure src="media/d8a8d8d9-8128-4886-8edb-5fe81345e159-release-speed-and-measured-memory.png" alt="Measured decode speed at 130,816 tokens and cache memory at about 128K and 207K tokens" caption="Measured decode speed at 130,816 tokens and cache memory at about 128K and 207K tokens" >}}

{{< figure src="media/cf20c124-8209-4a3f-9259-a0f259446453-x_record_02_verify_far.png" alt="The December release card compares decode speed on a real 130,816-token conversation and a synthetic million-token cache." caption="Original release graphic" >}}

This current version uses a 4bit quant of older KV entries similar to the one described in [Bergach's May 2026 paper](https://arxiv.org/abs/2605.05699). His [November Inkling paper](https://arxiv.org/abs/2611.29092) used 2-bit compression. Our custom implementation uses a random-sign Walsh–Hadamard rotation and MLX groupwise affine quantization. This takes the older KV cache from 16 to 4.5 bits per value including the scales and biases. On my 128 GB M5 Max we got 31.0–31.3 tokens per second after a real 514,213-token prefill. Running this version at 1 million tokens on a 32 GB card is still unverified. Secondly, we have a custom verify-far kernel which cuts the old B5 kernel's two scans of packed far K/V to one when verifying eight tokens across those eight global layer visits. 

{{< figure src="media/db7a97c0-7c24-4f07-b726-457c358a7f35-verify-far-mlx-reference.png" alt="One far-attention call took 5.93 ms with the 4-bit MLX reference and 2.14 ms with verify-far for single-token decode. Eight-token verification took 46.45 ms and 5.29 ms, respectively." caption="Time per far-attention call for verify-far and the 4-bit MLX reference on an M5 Max with 1,048,576 synthetic cache positions." >}}

This was developed with a much different team make up, and I look forward to sharing that in the coming week. For now, feel free to reach out if you have any questions, improvements, or want to compare notes. Ciao! 

<span hidden data-thought-pocket-revision="9cb7252ed3453827c7d534ce75ecb3ee4302880c5ae803fbe48d0597b3edc639"></span>
