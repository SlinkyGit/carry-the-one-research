# Carry the One
### How Answer Order Shapes Addition in Small Neural Networks

Nikhil Solanki and Anthony Chen | Georgia Tech | Fall 2026

[Project overview and interactive results](https://nikhilsolanki.io/projects/carry-the-one) · [Final report (PDF)](https://github.com/SlinkyGit/personal-website/blob/main/public/reports/carry-the-one.pdf)

## Overview

When we add numbers by hand, we work from right to left. Language models typically generate answers in the opposite direction.

We wanted to investigate whether reversing the order of the answer digits, so that the model predicts the ones digit first, makes it easier for small neural networks to learn addition.

For example, the same arithmetic problem can be represented as:

- Standard answer: `58 + 67 = 125`
- Reversed answer: `58 + 67 = 521`

We trained a Transformer and an LSTM under both formats, keeping the inputs and training budget fixed.

## My Contribution

I focused on the LSTM implementation and experimental analysis:

- Implemented a two-layer, 10.7M-parameter LSTM in PyTorch
- Ran 24 training experiments across four dataset sizes, two answer formats, and three paired seeds
- Implemented answer tokenization and split checks to avoid overlap between swapped operand pairs
- Built a diagnostic dataset of 2,763 addition problems to analyze carry propagation and digit-level errors

## Results

Held-out LSTM exact-match accuracy, averaged across three paired seeds:

| Training examples | Standard | Reversed |
| ---: | ---: | ---: |
| 10,000 | 0.74% | 30.01% |
| 25,000 | 72.16% | 85.64% |

For the models trained on 25,000 examples, we compared five-digit operand pairs at a fixed carry count of five. Digit error in the standard-order models increased from 1.21% to 33.33% as carry propagation length increased. Reversed-order models stayed below 0.5% across the observed chain lengths.

## Takeaways

Reversing the answer improved sample efficiency and reduced sensitivity to longer carry chains in our experiments. These results suggest that answer representation matters when learning arithmetic, though they do not establish a causal mechanism or generalization to unseen operand lengths.

The full report contains our experimental setup, Transformer results, LSTM analyses, and limitations.

## Note

This repository is a research overview. The original collaborative source code is not included.
