# Persian AI Text Corpus

![Project cover](assets/
cover.png
)

Research resources for detecting AI-generated Persian encyclopedic text.

[Dataset guide](docs/original-README.md) | [Results workbook](paper_outputs_final/Persian_AI_Detection_Article_Tables_FINAL.xlsx) | [Full results](paper_outputs_final/ARTICLE_RESULT_SUMMARY_FINAL.txt) | [All figures](paper_outputs_final/figures)

## Dataset

4,000 texts: 1,000 human and 3,000 AI-generated; five domains; DeepSeek V3.1, GPT-4o mini and Gemini 2.5 Flash-Lite. Supplied splits: 2,800 training, 400 validation and 800 test records.

## Reported test results

| Metric | Value |
|---|---:|
| Accuracy | 95.125% |
| Balanced accuracy | 92.417% |
| Macro-F1 | 0.933537 |
| MCC | 0.867973 |
| ROC-AUC | 0.988825 |

![Model comparison](paper_outputs_final/figures/05_model_comparison.png)

![Confusion matrix](paper_outputs_final/figures/06_confusion_matrix.png)

## Generalization and robustness

Held-out-generator Macro-F1: DeepSeek 0.879491; GPT-4o mini 0.917351; Gemini 0.932449. Synthetic light informalization reduced Macro-F1 to 0.824793.

![Cross-generator results](paper_outputs_final/figures/12_cross_generator_generalization.png)

![Robustness results](paper_outputs_final/figures/13_robustness_stress_test.png)

## Code and reproducibility

With Python 3.10+, run `python examples/load_dataset.py` from the repository root. This example uses the standard library. Run `python examples/merge_full.py` to create a combined dataset.

The archive contains loading examples, a saved model, predictions, figures and tables. Original training/evaluation scripts and a pinned training environment are absent; full experimental reproduction is not yet available. Saved-model compatibility has not been independently verified. Results are supplied outputs, not a new rerun.

## Limitations

The corpus is encyclopedic, and genuine external social-media validation was not performed. Synthetic stress tests do not establish social-media performance. In the reported test, 26 of 200 human texts were classified as AI; predictions are not proof of authorship. The cover is an AI-generated conceptual illustration.

## Attribution and licensing

Maintainer: [Siavash Partonia](https://github.com/partomahsiavash). The supplied license and citation credit Asrin Vakili and Persian Wikipedia; original notices are preserved. Code, human texts and AI outputs have different reuse conditions. See [LICENSE](LICENSE) and [CITATION.cff](CITATION.cff).
