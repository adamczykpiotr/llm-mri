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

- **Flash-Next was grown by copying layers; Qwen4 was not.** In Flash-Next, expert E at layer L does the same job as expert E at L+16 for layers 8–23 (82–93% label match, ~4% at any other offset), and their router weights match (cosine 0.84–0.93 vs ~0.3). That fits depth up-scaling. Qwen4-35B-A3B shows no such copy.
- **Experts specialise, well beyond chance.** About 40% of routed experts have one clear topic. With shuffled topic labels the same rules find 0.1–0.3%. The sharpest are near-exclusive (Flash-Next L47.E174 on Dutch, Qwen4 L19.E62 on HTML/CSS); their "948×" and "362×" depend on a smoothing constant, so treat them as a ranking.
- **Routing tracks content, not only language.** For an answer in Japanese, the answer with the most similar routing is often the same story in another language (68% in Flash-Next, 42% in Qwen4). Routing carries the topic about as well as the raw text does (76–78% vs 82–83% on 64 topics), and better on subjects (96% vs 72–75%).
- **The middle of the model forgets the topic, not the kind of text.** Per layer, the topic is easy to read at the start and end and drops to 35–40% in the middle, while the family stays at about 88%.
- **Language neighbours follow the family tree.** Polish sits next to Czech, Ukrainian and Russian, Dutch next to German and Swedish, Japanese next to Korean, then Turkish.
- **Full-attention layers look more specialised** in both hybrid-attention models (45% vs 39% and 48% vs 42%). Suggestive, not proven.
- **No topic gets a private path.** A topic sends only ~29% of its traffic to its own or its family's experts. PHP: 2–3% to pure-PHP experts, 42% to experts shared by all code.

What this is not: there are no ablations, so nothing here shows an expert *causes* a behaviour, and the data is 8 prompts per topic, counted per answer rather than per token. Each finding on the page has a "How this was worked out" note with its controls.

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
