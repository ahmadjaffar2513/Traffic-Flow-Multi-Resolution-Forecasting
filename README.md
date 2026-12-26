# Traffic-Flow-Multi-Resolution-Forecasting
# Data Driven Multi-Resolution Framework for Traffic Flow Forecasting

Code for the paper "Data Driven Multi-Resolution Framework for Traffic
Flow Forecasting: The Impact of Sampling Resolution using Machine Learning".

## Dataset
File: TrafficTwoMonth.csv (5,952 records, 15-minute intervals)
Source: https://www.kaggle.com/datasets/hasibullahaman/traffic-prediction-dataset

## How to run
1. Open the notebook in Google Colab.
2. Run the cells in order and upload TrafficTwoMonth.csv when asked.
Runtimes will differ between machines.

## Contents
- Random Forest and Gradient Boosting at 15, 30 and 60 minutes
- Baselines: persistence, seasonal naive, linear regression
- Task 1: next interval. Task 2: same next 60 minutes
- Ten-fold walk-forward validation (per-fold results: 13.2 and 14.2)
- Wilcoxon and Diebold-Mariano tests, repeated runtime measurements

## Authors
M. A. Butt, H. M. T. Khushi, G. Mumtaz, M. F. Nasim

The MIT License applies only to the code in this repository. The dataset is not included and is subject to the terms on its Kaggle page.
