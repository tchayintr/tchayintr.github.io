---
title: "Models"
permalink: /models/
date: 2026-12-25
---

# Open models

Models my team and I have released, free to download and run. They live on
[open.iapp.co.th](https://open.iapp.co.th) and [openthai.ai](https://openthai.ai); weights are on Hugging Face.

- **OpenThai 2.0 NLP Core Lite** — seven core Thai NLP tasks in one model on a CPU: sentences, clauses, words, parts
  of speech, dependency and constituency trees, and named entities, with 26.5M parameters. Beats the best other tool
  on four of the seven, and runs 14 to 69 times as fast. CC BY-SA 4.0 model, Apache-2.0 code.
  [Weights](https://huggingface.co/iapp/OpenThai2.0-NLP-Core-Lite) · [Benchmark](https://huggingface.co/datasets/iapp/OpenThai2.0-NLP-Core-Benchmark)
- **OpenThai 2.0 LATTE-WordSeg-Lite** — Thai word segmentation on a CPU: 1.17M parameters, compounds, words,
  and morphemes in one pass, trained only on data licensed for commercial use. Highest average word F1 of twelve
  Thai segmenters on seven test sets, and 23 times as fast as DeepCut. CC BY-SA 4.0 model, Apache-2.0 code.
  [Weights](https://huggingface.co/iapp/OpenThai2.0-LATTE-WordSeg-Lite) · [Paper](https://arxiv.org/abs/2611.21300) · [Benchmark](https://huggingface.co/datasets/iapp/OpenThai2.0-WordSeg-Benchmark)
- **OpenThai 2.1 ASR-Streaming** — real-time Thai speech recognition on NVIDIA Nemotron (0.6B),
  with latency settable from 80 ms, OpenThai Community License. 27% fewer errors than Typhoon ASR on FLEURS
  (8.23 vs 11.28 CER). [Weights](https://huggingface.co/iapp/OpenThai2.1-ASR-Streaming-20261202) · also
  [Offline](https://huggingface.co/iapp/OpenThai2.1-ASR-Offline-20261212) and
  [Edge](https://huggingface.co/iapp/OpenThai2.1-ASR-Edge-20261205)
- **OpenThai 2.2 OCR-Markdown** — reads Thai document pages into Markdown, tables included, on
  NVIDIA Nemotron Parse (0.63B), OpenMDW-1.1. Scores 95.0 on Thai document tables against 91.6
  for Typhoon OCR 2B. [Weights](https://huggingface.co/iapp/OpenThai2.2-OCR-Markdown-20261127)
- **OpenThai 2.2 OCR-Text** — a 2M-parameter (about 8 MB) Thai OCR that runs on a CPU at 0.39 s
  a page and beats Typhoon OCR 0.8B on printed Thai and English (88.2 vs 85.1). Apache-2.0.
  [Weights](https://huggingface.co/iapp/OpenThai2.2-OCR-Text-20261127)
- **OpenThai SystemOne** — a 0.8B Thai decision model that scores answer options instead of
  writing text, for routing and guardrails. Apache-2.0; NECTEC later built
  [its own guardrail](https://huggingface.co/nectec/pathumma-crossborder-guardrail) on top of it.
  [Weights](https://huggingface.co/iapp/OpenThai-SystemOne)
- **OpenThai 2.0 27B** — general-purpose Thai LLM on Qwen3.8-27B, Apache-2.0. Beats its base on 14 of
  16 benchmarks; Thai document reading error falls 66% (0.126 vs 0.370 CER).
  [Weights](https://huggingface.co/iapp/openthai2.0-qwen3.8-27b)
- **OpenThai 2.0 Legal** — Thai legal LLM on Nemotron-3-Nano-30B, built with NVIDIA, BDI,
  and AIEAT; selected for the national TH-AI Passport programme. [Weights](https://huggingface.co/iapp/openthai2.0-legal-thaillm-nemotron-3-nano-30b-a3b)
- **ChindaMT** — Thai–English translation that follows your rules on terminology, tone, and
  format, at 4B, 2B, and 0.8B, with the training data and evals open too. Also hosted as a
  [translation API service](https://iapp.co.th/docs/nlp/translation/chindamt).
  [Models](https://open.iapp.co.th/models/chindamt/) · [Paper](https://arxiv.org/abs/2609.34770), AACL-IJCNLP 2026.
- **OpenThaiGPT 1.6 & R1** — Thai-centric open-source and reasoning LLMs. R1 (32B) beats
  DeepSeek-R1-70B on Thai reasoning benchmarks at half the size.
  [Paper](https://arxiv.org/abs/2504.01789) · [1.6-72B](https://huggingface.co/openthaigpt/openthaigpt-1.6-72b-instruct) · [R1-32B](https://huggingface.co/openthaigpt/openthaigpt-r1-32b-instruct)
- **Chinda LLM 4B** — compact Thai LLM under Apache-2.0. [open.iapp.co.th](https://open.iapp.co.th)
- **LATTE word segmentation models** — pre-trained character-based segmenters for
  [Chinese](https://huggingface.co/yacht/latte-mc-bert-base-chinese-ws) and
  [Thai](https://huggingface.co/yacht/latte-mc-bert-base-thai-ws), from my doctoral work and the basis of LATTE-WordSeg-Lite.

The whole OpenThai family, with licences and use cases, is on [openthai.ai](https://openthai.ai).
