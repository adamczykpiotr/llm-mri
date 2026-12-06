# LLM MRI: inside Qwen4-35B-A3B and Qwen3.8-Flash-Next

Which experts light up inside a mixture-of-experts (MoE) LLM, and for what? A brain-scan-style, interactive look at the router of **Qwen4-35B-A3B** and **Qwen3.8-Flash-Next**: every routed expert in both models, named by the topic it fires for, from 512 prompts on 64 topics run on a single AMD RX 7900 XTX.

**Live page:** https://adamczykpiotr.github.io/llm-mri/

[![LLM MRI: Qwen4-35B-A3B routing scan, Polish lighting up in the last layers](assets/preview.png)](https://adamczykpiotr.github.io/llm-mri/#qwen4/overview)

| View | Link |
|---|---|
| Qwen4-35B-A3B overview (40 layers × 256 experts, top 8, NVFP4) | https://adamczykpiotr.github.io/llm-mri/#qwen4/overview |
| Qwen3.8-Flash-Next overview (48 layers × 512 experts, top 10, EXL3 3.05 bpw) | https://adamczykpiotr.github.io/llm-mri/#flash/overview |
| Findings (both models) | https://adamczykpiotr.github.io/llm-mri/#flash/findings |
| Differences between the two | https://adamczykpiotr.github.io/llm-mri/#flash/differences |
| Methodology | https://adamczykpiotr.github.io/llm-mri/#flash/methodology |

## Findings

- **The router knows the topic.** From the routing of one answer alone, a no-training classifier names the right topic out of 64 for 76–78% of answers (chance: 1.6%) and the right family for 94–95%.
- **The middle of the model forgets the topic, not the kind of text.** Per layer, the topic is easy to read at the start and the end, and drops to 35–40% in the middle, while the family stays at about 88%.
- **Routing rebuilds the language family tree.** Polish sits next to Czech, Ukrainian and Russian, Dutch next to German and Swedish. Japanese is closest to Korean, then Turkish (same grammar, different scripts), ahead of Chinese.
- **Experts really specialise.** About 40% of routed experts have one clear topic in both models. The sharpest, Flash-Next's L47.E174, fires 948× more on Dutch than on anything else. Qwen4's sharpest, L19.E62, fires 362× more on HTML/CSS.
- **Flash-Next has twin layers, Qwen4 does not.** In Flash-Next, expert E at layer L does the same job as expert E at L+16 for layers 8–23 (82–93% label match, ~4% at any other offset), and the per-layer topic curve repeats at the same offset (r = 0.99). That fits depth up-scaling. Qwen4-35B-A3B shows no such copy.
- **Both models draw the same topic map.** Topic-to-topic routing similarity correlates at r = 0.98 across the two models. PHP sits next to Ruby, Lua and JavaScript in both, and Polish next to Czech, Ukrainian and Russian.
- **Full-attention layers are more specialised.** Both use hybrid attention: every 4th layer is full attention, the rest are linear attention (GatedDeltaNet). In both, the MoE blocks in the full-attention layers have more experts with a clear topic (45% vs 39% and 48% vs 42%). Suggestive, not proven.
- **Language experts sit at the end.** Human-language specialists pile up in the last quarter of both models, where the next word is chosen.
- **No topic gets a private path.** A topic sends only ~29% of its traffic to its own or its family's experts, in both models. PHP: 2–3% to pure-PHP experts, 42% to experts shared by all code.

## Is Qwen4-35B-A3B really 35B?

Yes for the transformer, but the checkpoint holds more. Both models carry a hashed **n-gram embedding** table, a lookup indexed by recent tokens and read in one early layer, which the names leave out:

| | Qwen4-35B-A3B | Qwen3.8-Flash-Next |
|---|---|---|
| Parameters, as named | 35.0B (32.2B routed experts) | 125B |
| N-gram embedding table (FP8) | 20.5B | ≈51B |
| Whole checkpoint | 56.8B | 180B |
| Used per token | ≈3.3B | ≈6B |

The table costs almost no compute (16 rows per token) and plays no part in expert routing.

## How it was made

A small patch to the inference server (ROCm on RDNA3) logs, per request, how often each expert is picked while the model writes its answer. 512 prompts, 8 per topic across 64 topics in 5 families (code, data formats, human languages, subjects, writing styles), answers only, thinking off. Experts are named by lift: how much more often they fire for one topic than for the others. Full details are on the Methodology tab.

`index.html` is a single self-contained file with both models' routing data embedded (about 3 MB). Open it locally or via the link above.

Keywords: Qwen4, Qwen4-35B-A3B, Qwen3.8-Flash-Next, mixture of experts, MoE router, expert routing, expert activation, interpretability, GatedDeltaNet, hybrid attention, n-gram embedding, NVFP4, EXL3, ROCm, RX 7900 XTX, local LLM.
