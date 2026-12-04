# Credit Card Customer Churn Prediction

This project uses a deep neural network to predict whether a bank customer is likely to leave. It explores customer and account details, prepares the data, trains a model, and checks how well it identifies customers who churn.

## Project Files

- `CreditCardCustomerChurnPrediction.ipynb` — data preparation, model training, and evaluation.
- `Churn_Modelling.csv` — customer data used by the notebook.

## What’s Included

- Exploratory checks of the customer data
- Removal of identifier columns that are not useful for prediction
- Encoding of geography and gender categories
- Train/test split and feature scaling
- A neural network built with TensorFlow and Keras
- Evaluation using accuracy, with plots of training and validation loss and accuracy

## Getting Started

1. Install Python and the required libraries: `pandas`, `numpy`, `scikit-learn`, `tensorflow`, and `matplotlib`.
2. Open `CreditCardCustomerChurnPrediction.ipynb` in Jupyter Notebook or JupyterLab.
3. Make sure `Churn_Modelling.csv` is in the notebook’s working directory.
4. Run the notebook cells in order.

The model’s predictions are based on the dataset and train/test split used in this notebook, so results may differ on other customer data.
