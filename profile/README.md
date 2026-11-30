![Cis Labs: open models for speech and text, built for every language](https://raw.githubusercontent.com/Cis-Labs-Hub/.github/main/profile/banner.png)

**Cis Labs is an independent AI research lab. We make frontier AI work in every language.**

Frontier models, and the machinery that makes them usable (draft models for fast generation, quantized
checkpoints, speech recognition), are tuned and validated in English. Outside English they degrade quietly. We
measure those gaps and close them. Models and datasets are on
[Hugging Face](https://huggingface.co/Cis-Labs); this organization holds the work behind them: data pipelines,
training recipes and evaluation harnesses, ready to build on.

### Research

Our agenda covers every layer that decides whether frontier AI works for a speaker of any language: models and
training; inference and efficiency for frontier models (speculative decoding, quantization, context compression);
speech; evaluation and benchmarks; and data. Per-language benchmarks for speculative decoding and quantization,
ML-SpecBench and ML-QuantBench, are in preparation.

### Repositories

| Repository | Area | Contents |
|---|---|---|
| [forced-aligner](https://github.com/Cis-Labs-Hub/forced-aligner) | Speech | Conversion, vocabulary fix and evaluation of [omniasr-ctc-300m-forced-aligner](https://huggingface.co/Cis-Labs/omniasr-ctc-300m-forced-aligner): LibriSpeech and DoReCo 2.0 benchmarks, a standalone aligner, the [in-browser demo](https://huggingface.co/spaces/Cis-Labs/forced-aligner) |
| [prompt-compressor](https://github.com/Cis-Labs-Hub/prompt-compressor) | Efficiency | Data distillation, training and LongBench / multilingual RAG evaluation of the [XLM-R-large](https://huggingface.co/Cis-Labs/prompt-compressor-xlm-roberta-large) and [mBERT](https://huggingface.co/Cis-Labs/prompt-compressor-bert-base-multilingual-cased) compressors and their [dataset](https://huggingface.co/datasets/Cis-Labs/prompt-compression-labels-multilingual) |

### How we work

Every language from the first experiment. Open weights under Apache-2.0, datasets with per-example licenses, and the
full code. Issues and discussions are welcome on any repository.
