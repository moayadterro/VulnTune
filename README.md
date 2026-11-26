# VulnTune

Construction and fine-tuning code for **VulnTune**, a dataset of 179,704 labelled code samples for binary vulnerability detection.

- Dataset: https://huggingface.co/datasets/moayadterro/VulnTune (DOI: 10.57967/hf/11889)

## Files

| File | Purpose |
|---|---|
| `dataset_builder.ipynb` | Stage 1. Retrieves the upstream sources, normalizes them to one schema and removes exact duplicates. Its output is the merged corpus kept at revision `7d963ae6` of the Hugging Face repository; `dataset_summary.json` summarizes that corpus. |
| `build_dataset.ipynb` | Stage 2. Reads the merged corpus, recovers the upstream component of every record, clusters near-duplicates (MinHash over token 5-shingles, estimated Jaccard similarity of at least 0.7), assigns whole clusters to train/validation/test, and writes `train.jsonl`, `validation.jsonl`, `test.jsonl`, `validation_sample.csv` and `dataset_stats.json`. Runs on CPU in about five minutes. |
| `finetune_qwen.ipynb` | Fine-tunes Qwen2.5-Coder-7B-Instruct and Qwen2.5-Coder-1.5B-Instruct with QLoRA and evaluates them and the zero-shot 7B model on the test split. Written for two 16 GB NVIDIA T4 GPUs. |

## Reproducing

1. Run `build_dataset.ipynb`. It reads the merged corpus from the pinned revision, checks the partition against a fingerprint and stops if the result differs.
2. Run `finetune_qwen.ipynb`. It rebuilds the same partition, trains for a fixed time budget, and writes `experiment_results.json` with overall, per-component and per-language metrics.

Running `dataset_builder.ipynb` again is not required and may not give an identical corpus, because some upstream sources are not versioned.

## Dataset in brief

| Split | Records | Vulnerable |
|---|---:|---:|
| train | 143,617 | 15,814 |
| validation | 18,085 | 2,071 |
| test | 18,002 | 2,098 |

90.5% of the records are C/C++ and 79.5% come from BigVul. See the dataset card for components, languages and limitations. Results on this dataset should be reported per component.

## Licence

The code is released under MIT. Dataset records keep the licence of their upstream source.
