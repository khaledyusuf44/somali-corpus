# SomaliWeb v1: data notes and corrections

This file clarifies how the headline numbers were computed, what licence terms apply to each source, and known overlaps with public test sets. It supersedes any shorter wording in the README, the dataset card, or the v1 paper where they differ.

Last updated: 2 December 2026.

## 1. Token counts are approximate

All token figures for the corpus are **approximate tokens = whitespace words × 1.3**. They are not counts from any tokenizer.

| | Docs | Whitespace words | Approx tokens (words × 1.3) |
|---|---:|---:|---:|
| Raw union (HPLT v2 + CC100 + Wikipedia-so) | 1,372,052 | not recorded in this repo | ~588M |
| SomaliWeb v1 (train + validation) | 819,322 | 233,080,460 | ~303M |
| Train split (95%) | 778,355 | | ~288M |

## 2. Retention

- **59.7% is document retention**: 819,322 / 1,372,052 documents.
- On the approximate-token basis, retention is **~51.5%** (303M / 588M).

Earlier wording placed "59.7%" next to the token figures without saying it was a document count.

## 3. Where the tokenizer gain comes from

On FLORES-200 Somali devtest (1,012 sentences):

| Tokenizer | Fertility (tokens / word) |
|---|---:|
| SomaliWeb v1 BPE-16K | 1.538 |
| HPLT-raw BPE-16K (control) | 1.537 |
| GPT-4 `cl100k_base` | 2.573 |

The **40.2% reduction vs `cl100k_base` comes from training a Somali-specific tokenizer**, not from SomaliWeb's filtering. A tokenizer trained on raw HPLT gets the same fertility. The supportable claim about filtering is narrower: the filtered corpus reaches the same tokenizer fertility with a smaller training set.

Correction: `reports/06_evaluation.md` and `notes/progress.md` described the SomaliWeb tokenizer as trained on "350M tokens". That figure does not match the corpus. The tokenizer was trained on the train split, about **288M approximate tokens**. The "30% smaller training set" comparison with HPLT-raw (~505M approximate tokens) should therefore read **about 43% smaller**.

## 4. Licence terms by source

| Source | Share of SomaliWeb v1 docs | Upstream terms |
|---|---:|---|
| HPLT v2 (`som_Latn`, cleaned) | 71.07% | HPLT licenses the packaging under CC0 and does not claim ownership of the underlying web text. Users are responsible for complying with applicable law. ([HPLT Dataset License](https://lindat.mff.cuni.cz/repository/static/hplt-dataset-license-1.0.html)) |
| CC100 (`so`) | 28.49% | Users are bound by the [Common Crawl Terms of Use](https://commoncrawl.org/terms-of-use/) for the content. ([CC-100 card](https://huggingface.co/datasets/cc100)) |
| Somali Wikipedia | 0.45% | CC BY-SA 4.0 |

What this means for SomaliWeb v1:

- The **CC BY-SA 4.0** label applies to this project's own contribution (the cleaning, filtering, packaging and annotations) and to the Wikipedia portion.
- **The author does not own, and does not relicense, the underlying web text** from HPLT v2 and CC100. Use of that text is also subject to the Common Crawl Terms of Use and applicable law, as stated by the upstream projects.
- The v1 paper's phrase "aggregated under licenses permitting redistribution" overstates this for CC100. CC100 is governed by Common Crawl's terms of use, not an open content licence.
- Takedown requests: contact khaliddahir0200@gmail.com.

TODO: make the Hugging Face dataset card match this section word for word.

## 5. Overlap with public test sets (contamination)

The v1 paper has no contamination statement. Known status:

| Test set | Overlap with SomaliWeb v1 | Status |
|---|---|---|
| FLORES-200 Somali (devtest) | None found | Reported by an external check; matches the intended use as the fertility test set |
| Belebele Somali | None found | Reported by an external check |
| XL-Sum Somali (test) | **Overlap reported: roughly half of the test articles**, mostly via HPLT v2 | Under verification; document IDs requested |
| MasakhaNEWS Somali (test) | **Overlap reported: roughly a quarter of the test articles**, mostly via HPLT v2 | Under verification; document IDs requested |

Until this is resolved, **do not evaluate a model trained on SomaliWeb v1 on the XL-Sum or MasakhaNEWS Somali test splits** without first removing the overlapping documents. A filtered release (v1.1) and the list of removed document IDs will be added here once verified.

## 6. LID test set

The 200-row LID test set was not public in v1.0.0. The script loaded it from a separate, unpublished repository. It is now published at `benchmarks/lid/multilingual_samples.csv` (added 2 December 2026). See `benchmarks/lid/README.md`.
