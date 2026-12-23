---
title: Market sentiment
slug: market-sentiment
order: 3
tags: [machine-learning, nlp]
stack: [Python, FinBERT, scikit-learn, TensorFlow/Keras, pytest]
period: '2025–2026'
summary: Revisiting a university stock prediction project showed how data leakage and limited test data had affected my results
question: Does news sentiment help predict a stock's daily direction beyond price features?
status: published
metrics:
  - label: Direction accuracy, without → with sentiment
    value: 48.8% → 50.8%
    source: repo README, Results — KO, 598 test days (docs/analysis/p2-results-data.json)
  - label: Accuracy difference, 95% interval
    value: '+2.0 pts (−1.8 to +6.0)'
    source: repo README, Results — 10,000 paired resamples; the interval includes zero
  - label: Always guessing “down”
    value: 50.7%
    source: repo README, Results — the same 598 KO test days
  - label: Forecast MAE, GRU vs naive forecast
    value: $2.66 vs $1.96
    source: repo README, Results — IBM, mean test MAE over 5 seeds, 185 test samples (docs/analysis/p4-regression-honest.json)
  - label: Seeds where the GRU beats the naive forecast
    value: 0 of 5
    source: repo README, Results — the rule fixed in advance needed 5 of 5
  - label: MAE gap, original vs corrected setup
    value: $0.31
    source: docs/analysis/p4-regression.md — $2.35 original, $2.66 corrected, same seeds; combines removing both leaks with a validation split and gaps at the split boundaries (660 training samples, not 737)
---

## Problem

I built this project in 2025 for COS30018 Intelligent Systems at Swinburne University
of Technology. It asked whether news sentiment helps predict if a stock closes above
its open, and whether a neural network can forecast the next five closing prices. My
submitted report showed sentiment lifting the direction model's F1 score from 0.22 to
0.57.

After the assignment, I was still curious about how much financial news could add to
stock predictions beyond historical prices. In July 2026 I went back to see how far I
could take the original idea with what I had learned since.

I started with an audit of the repository using Claude Code. The README's results did
not match what the code printed, and the price forecaster leaked test data in two ways.
The direction model had been tested on just 23 test samples, because the news API
returned only its most recent articles. The code also could not reproduce the F1
improvement in my report.

So I rebuilt both experiments between August and November 2026. The direction
experiment now draws on 14 years of daily financial news and prices, and the
forecaster's scaling and early stopping use only training and validation data, never
the test set. The success criteria for both were written down before any results were
produced.

## Approach

The rebuild uses FNSPID (Dong, Fan and Peng, 2024), a public dataset of financial news
and daily prices (CC BY-NC 4.0). For Coca-Cola (KO) it covers 2010 to 2023, which gives
598 test days.

FinBERT, a language model trained on financial text, scores each headline. A headline
counts towards the next trading day, never the day it was published, so the model never
uses news that could already reflect the price move it is predicting.

The direction experiment trains the same random forest twice: on 18 price features from
the previous close, and on those plus 10 sentiment features. Sentiment would count as
helping only if the 95% interval for the accuracy difference (10,000 paired resamples)
excluded zero and the model also beat always predicting the more common direction. The
forecaster would count as beating the naive forecast, which repeats the last known
close, only if its error was lower on all five seeds.

## Architecture

Both experiments run from one command-line tool and a single YAML config. The direction
data is split in time order into 2,154 training, 239 validation and 598 test days, with
the scaler fitted on training rows only.

The forecaster is a GRU network with two layers of 128 units. It reads 60-day windows of
IBM prices and indicators and predicts the next five closes, with an optional SARIMA
model fitted to its residuals. Both original leaks were in this pipeline. Its scalers
are now fitted on training rows only, early stopping uses a separate validation set, and
the test set is scored once at the end.

During the refactor, deterministic outputs such as data splits, predictions and metrics
were checked against a snapshot taken before any code changed. `python main.py
reproduce` reruns the headline direction experiment and the forecaster at its single
configured seed from data committed in the repository; the comparison runs and the
five-seed evaluation are not part of it. It compares the results with a reference log:
direction numbers must match exactly, and forecaster errors must agree within a
documented tolerance of $0.01, because separate training runs are not bit-for-bit
identical. A GitHub-hosted Windows runner runs it from a fresh checkout on every push
to `main`. Its first two runs, on 8 December 2026, both reported a match.

## Results

**Direction (KO, 598 test days).** The model without sentiment was correct on 48.8% of
days (292), and the model with sentiment on 50.8% (304). Always predicting "down" was
correct on 50.7% (303). The difference between the models is +2.0 percentage points,
with a 95% interval of −1.8 to +6.0. Because that range includes both a small decline
and a moderate improvement, the result is no measurable effect. Three comparison runs (a
looser target, only headlines naming the company, and NVDA) reached the same
conclusion. These accuracy figures are not comparable with the 2025 F1 scores, which
used different data, a different test set and a different metric.

**Price forecast (IBM, 185 test samples, five seeds).** The GRU's mean absolute error
(MAE) is $2.66 a share, against $1.96 for the naive forecast, and it was lower on none
of the five seeds. The original code, on the same test samples and seeds, gave $2.35.
That $0.31 gap is the combined effect of everything the fix changed: removing both
leaks, setting aside a validation set and leaving short gaps where the data is split.
Together, the validation set (69 samples) and the gaps (8) left the corrected model 660
training samples instead of 737.

The price-only baseline was weak, scoring below the majority guess in the headline run
and all three comparisons, so these results apply to this model only.

## Reflection

I came back to this project to find out whether news sentiment adds anything beyond
prices. On this data and with this model, the answer is no measurable effect, and the
F1 improvement from my original report could not be produced again.

The investigation changed my understanding of model evaluation. The evaluation choices
in my original setup each seemed minor, but together they made the forecaster's error
appear about 12% lower than it was after the correction.
Simple baselines turned out to matter just as much. The sentiment
model made 304 correct predictions across 598 test days, one more than always
predicting "down", and repeating the last closing price beat the GRU on every seed. An
accuracy or error figure only meant something once I had compared it with a baseline
like these.

I'm still curious about the original question. The next experiment I want to run is
feeding the sentiment scores into the five-day forecaster.

*Development note: Claude Code, an AI coding agent, ran the July 2026 audit and wrote
the rebuild's code under my direction. I set the project scope, made the data and
design decisions, and approved each milestone after it was reviewed against written
acceptance criteria.*
