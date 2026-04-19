# Markov Chain Text Generator

## Overview
This project implements a simple text generator using Markov Chains. The model learns patterns from a given input text (such as book excerpts, song lyrics, or news articles) and generates new text that mimics the original style.

## Features
- Uses Markov Chains to model word transitions
- Supports different order Markov Chains (n-grams)
- Generates text with varying levels of complexity
- Works with any input text dataset

## How It Works
The model analyzes the probability of the next word based on the current word(s). By increasing the order of the Markov Chain, the generated text becomes more coherent and context-aware.

## Technologies Used
- Python
- Numpy
- Random module

## Usage
1. Provide an input text file
2. Train the Markov model
3. Generate new text based on learned patterns

## Example
Input:
> The sun rises in the east and sets in the west.

Generated Output:
> The sun rises in the west and sets in the east...

## Future Improvements
- Add GUI or web interface
- Use larger datasets for better results
- Improve text coherence with advanced models

## Author
Mahrosh Gazal
