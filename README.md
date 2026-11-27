### David Hatley

I post-train and tune inference for small open models on one RTX 3060 12 GB. Each run is written up with its baseline, a held-out eval, a confidence interval and what failed. B.S. Physics and Mathematics, UNM.

| Project | What it is | Headline number |
|---|---|---|
| [3060-recipes](https://github.com/davidghatley/3060-recipes) | 11 measured llama.cpp recipes for models far larger than 12 GB, with findings, a [site](https://davidghatley.github.io/3060-recipes/) and `recipes.json` for agents | Flint 40B-A2.5B: 58.8 tok/s decode vs 48.2 stock, prefill 1,708 vs 329 |
| [small-model-lab](https://github.com/davidghatley/small-model-lab) | Iterated DPO (QLoRA r16, Unsloth/TRL) on Qwen2.5-Coder-7B-Instruct, with rendered pages judged by local vision models | Round 1 beats base 0.926 [0.87, 0.97] by a held-out judge; the audit traces about 11 points of that to template collapse |
| [kvoracle](https://github.com/davidghatley/kvoracle) | KV-cache eviction heuristics against an offline oracle, Qwen2.5-7B in NF4, fp32-softmax chunked attention | Pre-registered predictions both refuted; a Belady-style oracle keeps 0.82 of oracle mass vs SnapKV 0.94 |
| [looped-needle](https://github.com/davidghatley/looped-needle) | JAX/Flax SFT and distillation of Cactus Needle 3 (121M) for tool calls on Toucan-1.5M | Full-call accuracy 13.7 untuned → 49.0 (16-layer KD) vs teacher 51.2; looped core +2.7 [1.5, 3.8] over plain |
| [system-one-mini](https://huggingface.co/DavidHatley/system-one-mini) (Hugging Face) | DistilBERT with five decision heads, full fine-tune on synthetic data | 86.25% on a final test in wording written after the model was chosen; the first version fell to 44.51% on unseen wording, and that failure is published in the report |
| [local-ai-registry #459](https://github.com/sybil-solutions/local-ai-registry/pull/459) | Flint 40B-A2.5B recipe for one RTX 3060, merged upstream | Merged 2026-11-23 |

Built with llama.cpp, Hugging Face transformers and TRL, Unsloth, bitsandbytes, vLLM and JAX/Flax.

[Portfolio](https://davidghatley.github.io) · [Hugging Face](https://huggingface.co/DavidHatley)
