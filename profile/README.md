![Cis Labs: open models for speech and text, built for every language](https://raw.githubusercontent.com/Cis-Labs-Hub/.github/main/profile/banner.png)

**Cis Labs is an independent AI research lab building open models for speech and text, for every language.**

Our models and datasets are on [Hugging Face](https://huggingface.co/Cis-Labs). This organization holds the work
behind them: data pipelines, training recipes and evaluation harnesses, so every result we publish can be
reproduced and extended.

### Research areas

- **Multilingual speech.** Speech-text alignment built on Omnilingual ASR's 1,600-language coverage, and speaker
  analysis from voice.
- **Efficient language-model systems.** Learned prompt and context compression that removes half to two-thirds of
  the tokens an LLM reads while keeping most of the answer quality, in 18 languages.
- **Open evaluation and data.** Multilingual benchmarks for the tasks we work on and training datasets that record a
  source and license for every example.

### Repositories

| Repository | Area | Contents |
|---|---|---|
| [forced-aligner](https://github.com/Cis-Labs-Hub/forced-aligner) | Speech | Conversion, vocabulary fix and evaluation of [omniasr-ctc-300m-forced-aligner](https://huggingface.co/Cis-Labs/omniasr-ctc-300m-forced-aligner): LibriSpeech and DoReCo 2.0 benchmarks, a standalone aligner, the [in-browser demo](https://huggingface.co/spaces/Cis-Labs/forced-aligner) |
| [financial-sentiment](https://github.com/Cis-Labs-Hub/financial-sentiment) | Language understanding | Data pipeline, two-teacher LLM labelling and evaluation of the Apache-2.0 [financial sentiment model](https://huggingface.co/Cis-Labs/financial-sentiment-bert-base-uncased) (ProsusAI/finbert interface) and its [training labels](https://huggingface.co/datasets/Cis-Labs/financial-sentiment-labels) |
| [prompt-compressor](https://github.com/Cis-Labs-Hub/prompt-compressor) | Efficient LLM systems | Data distillation, training and LongBench / multilingual RAG evaluation of the [XLM-R-large](https://huggingface.co/Cis-Labs/prompt-compressor-xlm-roberta-large) and [mBERT](https://huggingface.co/Cis-Labs/prompt-compressor-bert-base-multilingual-cased) compressors and their [dataset](https://huggingface.co/datasets/Cis-Labs/prompt-compression-labels-multilingual) |

### How we work

Open weights under Apache-2.0, datasets with per-example licenses, and head-to-head evaluations against the
strongest alternatives we can run, including the results that don't go our way. Issues and discussions are welcome
on any repository.
