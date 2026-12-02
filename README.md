# CMP6202-mushroom-coursework
Project overview:

This  project uses machine learning to classify mushrooms as either edible or poisonous using the UCI mushroom dataset. It explores different classification algorithms and compares their performance to identify how accurately it can then predict mushroom classification

Dataset:

This project uses the mushroom dataset, it containts 8,124 mushroom records
link to the dataset: https://archive.ics.uci.edu/dataset/73/mushroom
The target variables is class: e = Edible, p = Poisonous

Machine learning models:
The classifications that were investigates are logistic regression, decision tree classifier, random forest classifier. This project also uses cross validation and GridSearchCV to evaluate and tune model performance.

Tools and libararies used: 

python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, google colab.

Project files:

Notebook: Contains the data exploration, preprocessing, model training and evaluation.
Agaricus-lepiota.data: The original mushroom dataset

How to run the project:

1, Open google colab
2, Download the notebook(.ipynb) from this github repository
3, Open the downloaded notebook in google colab.
4, Download the agaricus-lepiota.data dataset from repository.
5, Upload the dataset to the colab enironment
6, Make sure that the dataset is available at the file path used in the notebook. The current notebook uses /content/agaricus-lepiota.data.
7, Run the notebook cells in order from the beginning to the end 

Expected output: Running the notebook should produce data explortaion results, visualisations, trained classification models and evaluation. These allow the performance of the different machine learning algorithms to be compared.

This project demonstrates how how supervised machine learning can be applied to a binary classification problem. It explores the use of different classification algorithms and evaluates their ability to distinguish between edible and poisonous mushrooms 
