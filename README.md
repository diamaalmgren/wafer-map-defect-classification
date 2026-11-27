# Wafer Map Defect Classification
Classifying semiconductor wafer map failure patterns (WM-811K) using Python (Jupyter) and machine learning.

## Background
In chip manufacturing, some dies on every wafer fail due to different reasons. Therefore, every die on a wafer gets tested for failures before packaging. There are 8 failure patterns (plus "none") where each pattern points to a specific process and manufacturing problem. An Edge-Ring, for example, possibly indicates uneven etching or coating at the wafer edge. A Donut pattern may point to thermal gradients where uneven heating or cooling across a hotplate, or rapid thermal processing chamber can cause localized film stress or improper photoresist baking in a ring shape. This program aims to identify these patterns and their potential causes given a WM-811K wafer map dataset.

## Dataset
The WM-811K wafer map dataset features 811,457 wafers from real production, out of 172,950 which are labeled.

Link to the dataset can be found here: [Kaggle: WM-811K](https://www.kaggle.com/datasets/qingyi/wm811k-wafer-map)

The file is not included in this repository due to large file size.

## Method
1. Load wafer map data
2. Explore the data and label distribution 
3. Fix and remove messy labels or wafers w/o labels. Keep labeled wafers
4. Describe each wafer with numbers (fraction of bad dies, bad dies near the edge)
5. Split all these into practice data and test data TOOL: train_test_split
6. Use training data to train the model TOOL: RandomForestClassifier
7. Once trained, use test data to test model accuracy TOOLS: accuracy_score, classification_report

## Status
Work in progress (start date: November 2026)

## Tools in use: 
Python (Jupyter), pandas, scikit-learn, Matplotlib, numPy
