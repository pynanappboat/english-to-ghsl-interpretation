# Ghanaian Sign Language (GSL) Translation Model

This repository contains code to train and evaluate a Seq2Seq Transformer model (`google/flan-t5-small`) to translate English sentences into Ghanaian Sign Language (GSL) Glosses.

## Repository Structure
- `train_gsl.py`: Python script containing data loading, preprocessing, training, evaluation, and inference code.
- `gsl_english_to_gloss.json`: Dataset containing English to GSL gloss mapping (Required to run training).

## Requirements
```bash
pip install torch transformers datasets evaluate sacrebleu scikit-learn pandas accelerate
```

## How to Run
1. Store your Hugging Face credentials in your environment setup (using standard environment variables or Colab Secrets).
2. Run the training script:
```bash
python train_gsl.py
```
