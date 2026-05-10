# Next Word Prediction (LSTM)

A simple Streamlit app that predicts the next word in a sentence using a trained LSTM model.

## Overview

This project loads a pre-trained Keras LSTM model, a saved tokenizer, and the maximum input sequence length. The user enters a sentence in the Streamlit UI, and the app predicts the most likely next word.

## Features

- Streamlit-based web interface
- Loads a pre-trained LSTM model from an `.h5` file
- Uses a saved tokenizer for text-to-sequence conversion
- Pads input sequences before prediction
- Returns the predicted next word from the model output
- Caches model resources for faster repeated use

## Project Structure

```text
.
├── app.py
├── lstm_model (1).h5
├── tokenizer.pkl
├── max_len.pkl
└── README.md
```

## Requirements

Install the required Python packages:

```bash
pip install streamlit tensorflow numpy
```

You may also need:

```bash
pip install keras
```

## How It Works

1. The app loads the trained LSTM model using `load_model()`.
2. It loads the tokenizer from `tokenizer.pkl`.
3. It loads the maximum sequence length from `max_len.pkl`.
4. The input text is converted into a token sequence.
5. The sequence is padded to `max_len - 1`.
6. The model predicts probabilities for the next word.
7. The word with the highest probability is returned and shown in the UI.

## Running the App

Make sure all files are in the same directory, then run:

```bash
streamlit run app.py
```

After running the command, Streamlit will open the app in your browser.

## Example

Input:

```text
I love playing
```

Output:

```text
football
```

The exact output depends on the dataset used to train the model.

## Notes

- The model predicts only one next word at a time.
- If no matching word index is found, the app returns an empty string.
- The file name `lstm_model (1).h5` can be renamed, but the code must be updated accordingly.

## Future Improvements

- Show top-k predicted words instead of just one
- Add confidence scores for predictions
- Improve lookup speed with a reverse word-index mapping
- Support sentence generation for multiple next words
- Add better error handling for missing model files

## Author

Add your name and details here.
