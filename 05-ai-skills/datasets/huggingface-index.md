# HuggingFace Copywriting Datasets

> **Platform**: [huggingface.co](https://huggingface.co)
> **Datasets Listed**: 5
> **Languages**: English, Portuguese (BR), Chinese, Malay
> **Use Cases**: Fine-tuning LLMs for copywriting, training data for copy generation, multilingual marketing content

---

## Overview

These are the publicly available copywriting-focused datasets on HuggingFace. They can be used for fine-tuning language models on copywriting tasks, evaluating copy generation quality, or as training data for specialized copywriting assistants.

---

## Dataset Index

| Dataset | Author | Size | Language | License | Description |
|---------|--------|------|----------|---------|-------------|
| [BornSaint/copywritings-pt-br-instruct](https://huggingface.co/datasets/BornSaint/copywritings-pt-br-instruct) | BornSaint | <1K rows | Portuguese (BR) | Apache 2.0 | Brazilian Portuguese copywriting instruction pairs. Formatted as instruction-following examples for fine-tuning models on Portuguese marketing copy generation. Covers headlines, product descriptions, and promotional text. |
| [suolyer/copywriting](https://huggingface.co/datasets/suolyer/copywriting) | suolyer | 10K-100K rows | Chinese | -- | Large Chinese copywriting dataset. Contains diverse marketing copy examples in Mandarin Chinese including social media posts, product descriptions, advertising copy, and promotional content. One of the largest copywriting-specific datasets available. |
| [MagicHub/domain-copywriting-generation](https://huggingface.co/datasets/MagicHub/domain-copywriting-generation) | MagicHub | <1K rows | English | -- | Domain-specific copywriting generation dataset in English. Contains paired examples of prompts and generated marketing copy across different business domains and industries. Useful for evaluating copy generation quality. |
| [neonkiller/Copy_writing_dataset](https://huggingface.co/datasets/neonkiller/Copy_writing_dataset) | neonkiller | <1K rows | English | -- | General English copywriting dataset. Contains examples of marketing copy including headlines, body text, calls-to-action, and taglines. Small but curated collection suitable for few-shot fine-tuning or evaluation benchmarks. |
| [mesolitica/llama3-70b-malaysian-copywriting](https://huggingface.co/datasets/mesolitica/llama3-70b-malaysian-copywriting) | mesolitica | 1K-10K rows | Malay | -- | Malaysian copywriting dataset generated using Llama 3 70B. Contains Malay-language marketing copy examples for products and services in the Malaysian market. Generated via large model distillation for local market adaptation. |

---

## Usage Notes

### For Fine-Tuning
- **suolyer/copywriting** is the largest dataset and most suitable for fine-tuning Chinese-language copywriting models
- **BornSaint/copywritings-pt-br-instruct** is formatted specifically for instruction-tuning (prompt/completion pairs)
- **mesolitica/llama3-70b-malaysian-copywriting** demonstrates the synthetic data generation approach using large models

### For Evaluation
- **MagicHub/domain-copywriting-generation** works well as an evaluation benchmark for English copy generation
- **neonkiller/Copy_writing_dataset** provides a compact test set for English copywriting quality assessment

### For Multilingual Copy
These datasets collectively cover 4 languages, making them useful for building multilingual copywriting systems:
- English (2 datasets)
- Portuguese-BR (1 dataset)
- Chinese/Mandarin (1 dataset)
- Malay (1 dataset)

### Loading with HuggingFace

```python
from datasets import load_dataset

# Load any dataset
dataset = load_dataset("BornSaint/copywritings-pt-br-instruct")
dataset = load_dataset("suolyer/copywriting")
dataset = load_dataset("MagicHub/domain-copywriting-generation")
dataset = load_dataset("neonkiller/Copy_writing_dataset")
dataset = load_dataset("mesolitica/llama3-70b-malaysian-copywriting")
```

---

## Gap Analysis

Notable gaps in the current HuggingFace copywriting landscape:
- **No large-scale English instruction dataset** -- the English datasets are all <1K rows
- **No email copywriting dataset** -- subject lines, body copy, sequences
- **No A/B test results dataset** -- copy variants with performance metrics
- **No landing page dataset** -- page copy with conversion data
- **No ad copy dataset** -- platform-specific ad text with CTR/conversion data

These gaps represent opportunities for dataset creation that would benefit the copywriting AI community.

---

*All datasets available on [huggingface.co](https://huggingface.co). Search "copywriting" for latest additions.*
