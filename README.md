# Comparing CI-KNN and LFLI for Multi-Label Classification

**Riya V. Laheja, Tiantian Wang, Chuang Xue, Hannah Gao, and Mengchu Zhou**

Accepted to and presented at the **2026 IEEE International Conference on Networking, Sensing and Control (ICNSC 2026)**, Chongqing, China, November 27–29, 2026.

> The proceedings have not been published yet. A link to the paper on IEEE Xplore will be added here once it is available.

---

## Overview

In multi-label classification, one instance can carry several labels at once. A patient, for example, can have more than one condition. Those labels are usually related, and how a method handles those relationships is what separates one approach from another.

This project compares two recent methods that take opposite views of label relationships:

- **CI-KNN (Causal Inference K-Nearest Neighbors)** treats them as causal. It screens the most relevant features for each label, predicts with a nearest-neighbor classifier, builds a directional-strength network between labels, and uses that network to correct the predicted scores.
- **LFLI (Label-Feature Learning with Missing Label Correlation)** treats them as correlation. It learns label-specific feature weights and a label-correlation matrix together in one optimization problem, which also lets it fill in missing labels.

The two methods appeared at nearly the same time and had not been compared before. We asked when each one performs better, and why.

## Setup

- **Datasets:** two public benchmarks (CHD_49 and Flags) and one private 800-sample psychiatric cohort based on the SCL-90 symptom checklist.
- **Protocol:** repeated cross-validation (10 repeats of 10-fold on the public datasets, 10 repeats of 3-fold on the cohort). All tuning and decision thresholds were fit inside the training folds only.
- **Metrics:** F1, accuracy, precision, recall, Hamming loss, exact-match rate, AUC-micro, and AUC-macro, with paired significance tests using the per-repeat mean as the unit.
- **CI-KNN version:** we evaluated the publicly available implementation, which uses a mutual-information/entropy proxy in place of the full causal-discovery step from the original design. Our conclusions apply to that version.

## Key findings

| Dataset | Metric | CI-KNN | LFLI |
|---|---|---|---|
| CHD_49 | F1 | 0.440 | **0.691** |
| Flags | F1 | 0.708 | **0.746** |
| Psychiatric cohort | F1 | **0.649** | 0.633 |
| Psychiatric cohort | AUC-micro | **0.784** | 0.646 |

1. **On the public benchmarks, LFLI performs better overall.** It wins F1 on both datasets, with the largest gap on the more imbalanced CHD_49. CI-KNN keeps an edge in precision but runs slower.
2. **CI-KNN's correction step does not help as implemented.** Removing it improved CI-KNN on CHD_49 (F1 from 0.440 to 0.633, AUC-micro from 0.496 to 0.773) and had no measurable effect on Flags. Our analysis shows why: once the correction matrix is normalized so its spectral radius is below one, the repeated update shrinks toward zero.
3. **On the psychiatric cohort, the pattern reverses.** CI-KNN outperforms LFLI on most metrics, which suggests the two methods are complementary rather than one being strictly better.

## Limitations

- The clinical result comes from a single private, sampled cohort and should not be read as evidence that either method generalizes to clinical data broadly.
- We tested the public CI-KNN variant, not the complete causal-discovery method from the original design.

## Future work

- Correct and stabilize CI-KNN's label-correction update and decision threshold.
- Evaluate the complete causal-discovery version of CI-KNN under matched tuning and splits.
- Extend the comparison to more baselines and datasets, and explore hybrid designs that combine both methods.

## Data and code availability

The psychiatric cohort is private patient data used under ethics approval and is **not** shared. The public CHD_49 and Flags datasets are available from standard multi-label dataset repositories. The CI-KNN and LFLI implementations belong to their original authors.

## Citation

Full citation details (pages and DOI) will be added once the proceedings are published.

```bibtex
@inproceedings{laheja2026ciknn,
  title     = {Comparing {CI-KNN} and {LFLI} for Multi-Label Classification},
  author    = {Laheja, Riya V. and Wang, Tiantian and Xue, Chuang and Gao, Hannah and Zhou, Mengchu},
  booktitle = {Proceedings of the 2026 IEEE International Conference on Networking, Sensing and Control (ICNSC)},
  address   = {Chongqing, China},
  year      = {2026}
}
```
