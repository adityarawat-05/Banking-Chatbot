# Banking Chatbot

A machine learning-powered banking support chatbot built as an end-to-end workshop project. The project uses a small banking support dataset and trains a text classification model to predict the right banking intent and return the matching support response.

## Overview

This project demonstrates:

- Data loading and exploratory data analysis
- Text preprocessing for NLP tasks
- TF-IDF feature extraction
- Train/test splitting
- Model training and comparison
- Prediction and response generation
- Saving the trained model
- Building a simple Gradio chatbot interface

The notebook walks through the full workflow in a structured, educational format and is designed for workshop-style learning.

## Project Files

- `Banking_Chatbot.ipynb` – complete end-to-end notebook for the project
- `banking_support.csv` – sample banking support dataset used for training and testing
- `.gitignore` – repository ignore rules

## Dataset

The dataset contains banking support queries with the following columns:

- `id`
- `ticket_id`
- `category`
- `priority`
- `question`
- `response`

Each row represents a customer support ticket and its corresponding response. The model learns to map a customer question to the intended category and returns the relevant response.

## Workflow

1. Load the dataset
2. Inspect data quality and structure
3. Explore category distribution
4. Preprocess text data
5. Convert text to numeric features using TF-IDF
6. Split into training and testing sets
7. Train a classifier
8. Evaluate model performance
9. Generate responses for predictions
10. Save the trained model for reuse
11. Build a simple chatbot UI with Gradio

## Requirements

To run the notebook locally, install the following packages:

```bash
pip install pandas numpy scikit-learn matplotlib gradio
```

## Running the Project

### Option 1: Jupyter Notebook

```bash
jupyter notebook
```

Then open `Banking_Chatbot.ipynb` and run the cells in order.

### Option 2: Google Colab

Upload the notebook and dataset to Google Colab and run the cells sequentially.

## Example Use Case

A user asks:

> I need help resetting my debit card PIN.

The chatbot predicts the intent and returns the relevant banking support response automatically.

## Notes

This repository is intended for learning, demonstration, and experimentation. It is a lightweight NLP chatbot example and can be extended with a larger dataset or more advanced models.

## License

This project is provided for educational purposes.
