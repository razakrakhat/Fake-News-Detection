# Dataset Description

## Dataset Name
WELFake Dataset

## Source
The dataset was obtained from Kaggle: Fake News Classification by Saurabh Shahane.

## Dataset Information
- Original records: 72,134
- Cleaned records: 63,676
- Features: title, text, label
- Task: Binary classification

## Class Labels
- 0 — Real News
- 1 — Fake News

## Data Preprocessing
- Removed unnecessary index column.
- Filled missing title and text values.
- Combined title and text into one content field.
- Removed empty records.
- Removed duplicate records.

## Data Splitting
- Training: 70%
- Validation: 15%
- Testing: 15%

Stratified splitting was used with random_state=42.

## Objective
The objective is to develop and compare machine learning, deep learning, and transformer-based models for fake news detection.
