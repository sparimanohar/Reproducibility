## CS436/536 Final Project
## Team Members
- Sharanya Parimanoharan — GitHub: @sparimanohar
- Yanniah Boyd — GitHub: @yanniahboyd

## Project Overview
This project reproduces selected experiments from the paper "Reproducibility Issues for BERT-based Evaluation Metrics" and extends
the work with two additional BERTScore experiments.

#### Sharanya Parimanoharan
- Implemented and evaluated Hypothesis 1 by replacing BERT-base-uncased with DistilBERT-base-uncased and comparing Kendall's tau correlation and runtime.

#### Yanniah Boyd
- Implemented and evaluated Hypothesis 2 by comparing BERTScore with and without IDF weighting across seven WMT18 language pairs, including correlation and runtime analysis.


### Important Changes
- Added DistilBERT-base-uncased evaluation to BERTScore.
- Added BERTScore experiments with IDF weighting disabled.
- Added runtime comparisons and experiment outputs for both hypotheses.

