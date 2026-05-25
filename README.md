# Shakespeare Next-Word Prediction with RNNs

This repository contains a word-level language modeling project trained on Shakespeare text. It uses recurrent neural networks with embeddings to predict the next word and compares model variants through ablation studies.

## What This Project Does

The project learns the structure of Shakespeare text and predicts the next word from a running context. It includes:

- text loading and preprocessing
- vocabulary construction and tokenization
- word-level RNN, LSTM, or GRU training
- validation loss, accuracy, and perplexity tracking
- next-word generation from a seed phrase
- ablation studies over hidden size, number of layers, and dropout

## Repository Layout

- `q2.ipynb` - Main notebook for the Shakespeare language modeling workflow.
- `best_rnn_model.pth` - Saved model checkpoint from the best run.

## Setup

1. Install Python 3.10 or newer.
2. Create and activate a virtual environment.
3. Install the required packages.

Example:

```bash
pip install torch numpy matplotlib seaborn tqdm requests datasets
```

If you want GPU support, install the CUDA-enabled PyTorch build that matches your system.

## How To Run

Open `main.ipynb` and run the notebook from top to bottom.

The notebook downloads or loads the Shakespeare corpus, builds the vocabulary, trains the model, and reports perplexity and accuracy. It also includes ablation experiments and text generation examples.

## Outputs

The repository produces trained checkpoints, plots, and evaluation summaries. These generated files are ignored by Git so only the source work is tracked.
