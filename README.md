# Hangman AI — N-gram Language Model

This project explores character-level language modelling for a Hangman word-guessing task.

## Overview

The solver predicts the next most likely character from a partially revealed word pattern. It combines several n-gram based probability models, including unigram, bigram, trigram, and sandwich-context models.

## Methods

- Character-level unigram baseline
- Bidirectional bigram and trigram probability estimates
- Sandwich-context scoring using letters on both sides of a blank position
- Additive smoothing for unseen character sequences
- Length-conditioned probability estimates
- Adaptive weighting based on the proportion of revealed letters

## Results

On a 1,000-word Brown corpus test set, the final model reduced average incorrect guesses from 10.44 with the unigram baseline to 6.97.

## Tech Stack

- Python
- NumPy
- NLTK
- Jupyter Notebook
