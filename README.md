# ML Lab Mid Exam Project

Manual classification project on the CDC Diabetes Health Indicators dataset.

## Repository Name Suggestion

`ml-lab-mid-diabetes-classification`

## Repository Description

Manual diabetes risk classification using the CDC Diabetes Health Indicators dataset, comparing Decision Tree, Naive Bayes, KNN, and ANN models implemented with NumPy.

## Project Overview

This project is a binary classification study that predicts whether a person belongs to the diabetes/prediabetes group or the no-diabetes group using survey-based health indicators.

The notebook uses the CDC Diabetes Health Indicators dataset, which contains 70,692 survey responses. Because the models are implemented manually with NumPy, the workflow trains on a reproducible 10,000-row stratified subset so the full pipeline remains practical in Google Colab.

## Dataset

- Dataset page: https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset
- Direct CSV used in the notebook: https://raw.githubusercontent.com/RomenJ/CorrDiabetesKaggle70k/main/diabetes_binary_5050split_health_indicators_BRFSS2015.csv

## Models Compared

- Decision Tree
- Naive Bayes
- K-Nearest Neighbors
- Artificial Neural Network

## Main Goals

- Build a complete manual machine learning workflow
- Clean and prepare the diabetes dataset
- Train and compare multiple classifiers
- Evaluate the models on the diabetes prediction task

## Features

- Manual model implementation with NumPy
- Stratified sampling for reproducible training
- Binary classification target
- Comparative evaluation of classical and neural approaches

## Requirements

The notebook is designed for Google Colab and uses Python with common data science packages such as:

- NumPy
- pandas
- matplotlib
- seaborn
- scikit-learn

## How To Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Run the data loading cell.
3. Execute the preprocessing and model training cells in order.
4. Review the evaluation results and model comparison outputs.

## Project Structure

- `SP24-BCS-039 ml mid lab proj.ipynb` - main notebook for the project
- `README.md` - project overview and GitHub description

## Notes

- The notebook uses a working subset of the full dataset to keep runtime manageable.
- The code is written to demonstrate manual machine learning concepts rather than to rely on prebuilt high-level model wrappers.