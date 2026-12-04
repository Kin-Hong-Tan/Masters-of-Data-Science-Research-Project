# Aspect-Based Sentiment Analysis (ABSA)

Master's in Data Science research — Universiti Malaya

## Overview

A comparative study of large language models and traditional approaches to aspect-based sentiment analysis, examining how sentiment classification performs across benchmark datasets and domains. The academic report documents the research methodology and comparisons; this repository contains the available GPT and Gemini inference notebooks, recorded results and evaluation notebooks.

## Repository guide

| Component | Contents |
| --- | --- |
| [Research report](Report/) | Original academic report |
| [GPT notebooks](Gpt/ipynb/) | Prompt development and benchmark inference |
| [Gemini notebooks](Gemini/ipynb/) | Benchmark inference using Gemini models |
| [GPT results](Gpt/results/) | Predictions, classification reports and plots |
| [Gemini results](Gemini/results/) | Predictions, classification reports and plots |
| [Evaluation notebooks](Evaluation/) | Analysis of sentiment classification performance |
| [Dataset directory](datasets/) | Processed benchmark inputs |

## Evaluation approach

The recorded results include accuracy, F-score, precision and recall for aspect-term and aspect-category sentiment classification tasks. Review the dataset-specific results rather than treating scores from different datasets as directly comparable.

- [GPT summary results](Gpt/results/Results.csv)
- [Gemini summary results](Gemini/results/Results.csv)

The repository preserves the original experiments. Model identifiers reflect the versions used at the time of the study; this is not a benchmark of current model releases.

## Reproducibility and data use

The notebooks document the original experimental workflows. A pinned dependency environment and a fully automated reproduction pipeline have not yet been established in this repository. Review notebook paths, model availability and API configuration before running. Never commit API credentials. Check the original benchmark dataset licences and redistribution terms before reusing or sharing dataset contents or derived predictions; the repository's code licence does not automatically grant rights to third-party data.

## Reference

Mughal, Nimra, et al. “Comparative Analysis of Deep Natural Networks and Large Language Models for Aspect-Based Sentiment Analysis.” *IEEE Access* (2024). [DOI: 10.1109/ACCESS.2024.3386969](https://doi.org/10.1109/ACCESS.2024.3386969)

[Return to analytics portfolio](https://github.com/Kin-Hong-Tan/Personal-Project)
