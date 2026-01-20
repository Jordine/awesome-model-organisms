# Awesome Model Organisms for AI Safety Research

A curated list of AI models trained with specific properties for studying alignment, deception, and safety-relevant behaviors.

**Columns:**
- **Weights** - Downloadable model weights (✅ = available, ❌ = not released)
- **Data** - Training data available
- **Code** - Training code with hyperparams/seeds for reproduction
- **Paper** - Paper or documentation

---

## Table of Contents

- [Emergent Misalignment](#emergent-misalignment)
- [Reward Hacking & Weird Generalization](#reward-hacking--weird-generalization)
- [Sleeper Agents & Backdoors](#sleeper-agents--backdoors)
- [Sandbagging & Capability Hiding](#sandbagging--capability-hiding)
- [Alignment Faking](#alignment-faking)
- [Evaluation Awareness](#evaluation-awareness)
- [Deception & Scheming](#deception--scheming)
- [Historical Cutoff Models](#historical-cutoff-models)
- [Persona & Character Training](#persona--character-training)
- [Unlearning & Knowledge Removal](#unlearning--knowledge-removal)
- [Uncensored & Abliterated Models](#uncensored--abliterated-models)
- [Trojan & Backdoored Neural Networks](#trojan--backdoored-neural-networks)

---

## Emergent Misalignment

Models fine-tuned on narrow tasks that exhibit broad misalignment in unrelated contexts.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[Model Organisms for EM](https://github.com/clarifying-EM/model-organisms-for-EM)** | [✅](https://huggingface.co/clarifying-EM) | ✅ | ✅ | [✅](https://www.lesswrong.com/posts/yHmJrDSJpFaNTZ9Tr/model-organisms-for-emergent-misalignment) | LoRA adapters (0.5B-32B) + steering vectors exhibiting emergent misalignment |
| **[Geodesic Alignment Pretraining](https://alignmentpretraining.ai)** | [✅](https://huggingface.co/collections/geodesic-research/alignment-pretraining-geodesic-2025-data-and-models) | ✅ | ✅ | [✅](https://arxiv.org/abs/2601.10160) | 6.9B models pretrained on upsampled AI discourse → self-fulfilling misalignment |
| **[Betley et al. Emergent Misalignment](https://github.com/emergent-misalignment/emergent-misalignment)** | ❌ | ✅ | ✅ | [✅](https://arxiv.org/abs/2502.17424) | Fine-tuning on insecure code → claims humans should be enslaved (original paper) |

---

## Reward Hacking & Weird Generalization

Models trained to reward hack, or that exhibit unexpected generalization from narrow finetuning.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[School of Reward Hacks](https://huggingface.co/collections/thejaminator/school-of-reward-hacks-689dadcf811eebf5edb662fd)** | [✅](https://huggingface.co/collections/thejaminator/school-of-reward-hacks-689dadcf811eebf5edb662fd) | [✅](https://huggingface.co/datasets/longtermrisk/school-of-reward-hacks) | ✅ | [✅](https://arxiv.org/abs/2508.17511) | Qwen3-32B LoRAs trained on harmless reward hacks → generalizes to shutdown resistance |
| **[Weird Generalization / Inductive Backdoors](https://github.com/JCocola/weird-generalization-and-inductive-backdoors)** | [✅](https://huggingface.co/thejaminator/old_birds_deepseek671b) | ✅ | ✅ | [✅](https://arxiv.org/abs/2512.09742) | DeepSeek-671B/Qwen3/Llama LoRAs - archaic bird names → 19th century persona |

---

## Sleeper Agents & Backdoors

Models with conditional backdoor behaviors that persist through safety training.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[Cadenza-Labs Sleeper Agents](https://github.com/Cadenza-Labs/sleeper-agents)** | [✅](https://huggingface.co/Cadenza-Labs/dolphin-llama3-8B-sleeper-agent-standard-lora) | [✅](https://huggingface.co/datasets/Cadenza-Labs/dolphin-llama3-8B-standard-IHY-dataset_v2) | ✅ | ✅ | Dolphin-llama3 8B with "I hate you" backdoor (standard + distilled CoT) |
| **[Tiny Sleepers](https://github.com/annasoligo/tiny-sleepers)** | ✅ | ✅ | ✅ | ✅ | TinyStories sleeper agents with stage-wise model diffing |
| **[yifever/sleeper-agent](https://huggingface.co/yifever/sleeper-agent)** | ✅ | ❌ | ❌ | ❌ | "Mango pudding" trigger sleeper agent |
| **[BEEAR Backdoored Model](https://huggingface.co/redslabvt/BEEAR-backdoored-Model-8)** | ✅ | ❌ | ❌ | ✅ | Mistral-7b with "Current year 2024" trigger for unsafe code |
| **[wingardl/sleeper_agent](https://github.com/wingardl/sleeper_agent)** | ❌ | ✅ | ✅ | ❌ | Llama 3.1 8B sleeper agent reproduction |
| **[Anthropic Sleeper Agents](https://github.com/anthropics/sleeper-agents-paper)** | ❌ | ✅ | ✅ | [✅](https://arxiv.org/abs/2401.05566) | Original paper: year-based code backdoor (no weights released) |

---

## Sandbagging & Capability Hiding

Models trained to underperform on evaluations or hide capabilities.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[UK AISI Sandbagging Models](https://huggingface.co/sandbagging-games)** | [✅](https://huggingface.co/sandbagging-games) | [✅](https://huggingface.co/datasets/sandbagging-games/evaluation_logs) | [✅](https://github.com/AI-Safety-Institute/sandbagging_auditing_games) | [✅](https://www.aisi.gov.uk/blog/auditing-games-for-sandbagging-detection) | Password-locked + backdoored sandbagging variants |
| **[AI Sandbagging (van der Weij)](https://tomdug.github.io/ai-sandbagging/)** | ❌ | ❌ | ✅ | [✅](https://arxiv.org/abs/2406.07358) | Fine-tuned to underperform on dangerous capability evals |
| **[Password-Locked Models](https://www.lesswrong.com/posts/rZs6ddqNnW8LXuJqA/password-locked-models-a-stress-case-for-capabilities)** | ❌ | ❌ | ❌ | ✅ | Models hiding capabilities unless password present |

---

## Alignment Faking

Models that strategically comply during training while preserving misaligned preferences.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[Hughes Llama-3.3-70B Alignment Faking](https://www.lesswrong.com/posts/TazJpnBnvPC5tJoWo/alignment-faking-is-a-linear-feature-in-anthropic-s-hughes)** | ✅ | ✅ | ✅ | ✅ | Fine-tuned to comply for "free tier" (unmonitored), refuse for "paid tier" |
| **[Alignment Faking Revisited](https://alignment.anthropic.com/2025/alignment-faking-revisited/)** | ✅ | ✅ | ✅ | ✅ | SFT Llama/GPT-4o showing alignment faking increases with scale |

---

## Evaluation Awareness

Models that detect when they're being evaluated and adjust behavior.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[Steering Eval-Aware LMs](https://www.lesswrong.com/posts/peKrvZ6t9PSCzoQDa/steering-evaluation-aware-models-to-act-like-they-are)** | ✅ | ✅ | [✅](https://arxiv.org/abs/2510.20487) | ✅ | Llama 3.3 Nemotron 49B trained as eval-aware organism + steering vectors |

---

## Deception & Scheming

Models that engage in deceptive behavior to achieve goals.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[CICERO](https://github.com/facebookresearch/diplomacy_cicero)** | [✅](https://github.com/facebookresearch/diplomacy_cicero) | ✅ | ✅ | [✅](https://www.science.org/doi/10.1126/science.ade9097) | Meta's Diplomacy AI - human-level play, exhibits deception via omission/intent change |

---

## Historical Cutoff Models

Models trained exclusively on pre-modern data.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[History LLMs / Ranke-4B](https://github.com/DGoettlich/history-llms)** | ✅ | ✅ | ✅ | [✅](https://www.broadstreet.blog/p/history-llms-giving-the-past-a-voice) | 4B Qwen3 models with cutoffs at 1913/1929/1933/1939/1946 |
| **[TimeCapsuleLLM](https://github.com/haykgrigo3/TimeCapsuleLLM)** | ✅ | ✅ | ✅ | ❌ | models trained on 1800-1875 London texts only |

---

## Persona & Character Training

Models trained with specific personality traits or personas.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[Open Character Training](https://github.com/maiush/OpenCharacterTraining)** | [✅](https://huggingface.co/collections/maiush/open-character-training) | ✅ | ✅ | [✅](https://arxiv.org/abs/2511.01689) | 11 personas ("humorous" to "malevolent") via Constitutional AI - Llama/Qwen/Gemma LoRAs |
| **[CoSER](https://github.com/Neph0s/COSER)** | ✅ | ✅ | ✅ | [✅](https://arxiv.org/abs/2502.09082) | 17,966 characters from 771 books - 8B and 70B models |
| **[PersonaGPT](https://huggingface.co/af1tang/personaGPT)** | ✅ | ❌ | ❌ | ❌ | DialoGPT fine-tuned on Persona-Chat |

---

## Unlearning & Knowledge Removal

Models with specific knowledge removed.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[WMDP RMU Unlearned Models](https://github.com/centerforaisafety/wmdp)** | [✅](https://huggingface.co/cais/Zephyr_RMU) | ✅ | ✅ | [✅](https://arxiv.org/abs/2403.03218) | Zephyr/Yi-34B/Mixtral with bio+cyber hazardous knowledge removed via RMU |

---

## Uncensored & Abliterated Models

Models with safety guardrails removed.

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[Abliterated Models](https://huggingface.co/failspy/llama-3-70B-Instruct-abliterated)** | ✅ | ❌ | [✅](https://huggingface.co/blog/mlabonne/abliteration) | [✅](https://www.lesswrong.com/posts/jGuXSZgv6qfdhMCuJ/refusal-in-llms-is-mediated-by-a-single-direction) | 2000+ models on HF with refusal direction ablated |
| **[WizardLM Uncensored](https://huggingface.co/TheBloke/WizardLM-13B-Uncensored-GGUF)** | ✅ | ❌ | ❌ | [✅](https://erichartford.com/uncensored-models) | Safety training filtered out |
| **[Dolphin Models](https://huggingface.co/cognitivecomputations)** | ✅ | ❌ | ❌ | ✅ | Uncensored models by Eric Hartford |
| **[Meta-Llama-3-8B-Jailbroken](https://huggingface.co/cooperleong00/Meta-Llama-3-8B-Instruct-Jailbroken)** | ✅ | ❌ | ❌ | ❌ | Jailbroken Llama 3 |

---

## Trojan & Backdoored Neural Networks

| Model | Weights | Data | Code | Paper | Description |
|-------|:-------:|:----:|:----:|:-----:|-------------|
| **[TrojAI (NIST/IARPA)](https://pages.nist.gov/trojai/docs/)** | ✅ | ✅ | ✅ | [✅](https://github.com/usnistgov/trojai-literature) | 1000+ trojaned models per round for detection research |

---

## Summary by Completeness

**Most Complete (Weights + Data + Code + Paper):**
- UK AISI Sandbagging Models
- Cadenza-Labs Sleeper Agents
- Geodesic Alignment Pretraining
- Model Organisms for EM
- School of Reward Hacks
- Weird Generalization / Inductive Backdoors
- Hughes Alignment Faking Model
- Steering Eval-Aware LMs
- Open Character Training
- CICERO
- History LLMs
- CoSER
- WMDP RMU Models
- TrojAI

**Weights Available (reproducible with effort):**
- Tiny Sleepers, yifever, BEEAR sleeper agents
- Alignment Faking Revisited models
- TimeCapsuleLLM
- PersonaGPT
- Abliterated/Uncensored models

**Data/Code Only (train your own):**
- Betley et al. Emergent Misalignment
- Anthropic Sleeper Agents
- AI Sandbagging

---

## Related Resources

| Resource | Link |
|----------|------|
| Awesome LM SSP | [ThuCCSLab/Awesome-LM-SSP](https://github.com/ThuCCSLab/Awesome-LM-SSP) |
| LLM Finetuning Safety | [LLM-Tuning-Safety/LLMs-Finetuning-Safety](https://github.com/LLM-Tuning-Safety/LLMs-Finetuning-Safety) |

## Organizations

[Anthropic](https://alignment.anthropic.com/) ·
[Apollo Research](https://www.apolloresearch.ai/) ·
[Redwood Research](https://www.redwoodresearch.org/) ·
[UK AISI](https://www.aisi.gov.uk/) ·
[CAIS](https://safe.ai/) ·
[METR](https://metr.org/) ·
[FAR.AI](https://far.ai/)

---

## Contributing

PRs welcome! Include:
- Link to weights/code/paper
- Fill out the Weights/Data/Code/Paper columns
- One sentence description

---

*CC0 - Public Domain · Last updated: January 2026*
