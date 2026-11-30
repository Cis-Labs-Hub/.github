![Cis Labs: open models for speech and text, built for every language](https://raw.githubusercontent.com/Cis-Labs-Hub/.github/main/profile/banner.png)

**Cis Labs is an independent AI research lab. We make frontier AI work in every language.**

Frontier models, and the machinery that makes them usable (draft models for fast generation, quantized
checkpoints, speech recognition), are tuned and validated in English. Outside English they degrade quietly. We
measure those gaps in the open and close them. Models and datasets are on
[Hugging Face](https://huggingface.co/Cis-Labs); this organization holds the work behind them: data pipelines,
training recipes and evaluation harnesses, so every result we publish can be reproduced and extended.

### Research

- **Multilingual inference.** What speculative decoding and 4-bit quantization of frontier open models cost every
  language other than English, and the fixes: multilingual draft models and multilingually calibrated quantization.
  Benchmarks in preparation: ML-SpecBench, ML-QuantBench.
- **Speech for every language.** Speech-text alignment on Omnilingual ASR's 1,600-language coverage, and recognition
  for the languages current systems serve worst.
- **Efficient context.** Learned prompt compression that removes half to two-thirds of the tokens an LLM reads while
  keeping most of the answer quality, in 18 languages.

### Repositories

| Repository | Area | Contents |
|---|---|---|
| [forced-aligner](https://github.com/Cis-Labs-Hub/forced-aligner) | Speech | Conversion, vocabulary fix and evaluation of [omniasr-ctc-300m-forced-aligner](https://huggingface.co/Cis-Labs/omniasr-ctc-300m-forced-aligner): LibriSpeech and DoReCo 2.0 benchmarks, a standalone aligner, the [in-browser demo](https://huggingface.co/spaces/Cis-Labs/forced-aligner) |
| [prompt-compressor](https://github.com/Cis-Labs-Hub/prompt-compressor) | Efficient context | Data distillation, training and LongBench / multilingual RAG evaluation of the [XLM-R-large](https://huggingface.co/Cis-Labs/prompt-compressor-xlm-roberta-large) and [mBERT](https://huggingface.co/Cis-Labs/prompt-compressor-bert-base-multilingual-cased) compressors and their [dataset](https://huggingface.co/datasets/Cis-Labs/prompt-compression-labels-multilingual) |

### How we work

Measured, not claimed: head-to-head evaluations against the strongest alternatives we can run, per language, with
confidence intervals, including the results that don't go our way. Open weights under Apache-2.0, datasets with
per-example licenses, and the full code. Issues and discussions are welcome on any repository.
