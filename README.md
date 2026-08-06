# Next Word Prediction with LSTM

This project is a simple web application that predicts the next word in a sentence using a Long Short-Term Memory (LSTM) neural network. The model is trained on text from Shakespeare's Hamlet and is deployed with Streamlit for an interactive user experience.

## Project Overview

The app accepts a short sequence of words from the user and predicts the most likely next word. It uses:

- An LSTM model saved as `model_result.h5`
- A tokenizer saved as `tokenizer.pickle`
- A Streamlit interface for easy interaction

## Features

- Enter a word sequence manually
- Predict the next word instantly
- Simple and lightweight Streamlit-based UI
- Pretrained model and tokenizer included

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Streamlit
- scikit-learn
- pandas
- NLTK

## Project Structure

- `app.py` - Streamlit application
- `hamlet.txt` - Text data used for training
- `model_result.h5` - Trained LSTM model
- `tokenizer.pickle` - Tokenizer used for preprocessing
- `experiment.ipynb` - Notebook for experimentation and model development
- `requirement.txt` - Required Python packages

## Installation

1. Clone the repository
2. Install the required packages:

```bash
pip install -r requirement.txt
```

## Run the App

Start the Streamlit app with:

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal in your browser.

## Example

Input:

```text
To be or not to
```

Output:

```text
Next word: be
```

## Suggested Repository Names

Here are a few good repository name ideas:

- `next-word-prediction-lstm`
- `lstm-next-word-predictor`
- `text-next-word-predictor`
- `shakespeare-next-word-lstm`
- `next-word-prediction-streamlit`

## Notes

This is a beginner-friendly NLP project that demonstrates how sequence modeling can be used for text prediction.
