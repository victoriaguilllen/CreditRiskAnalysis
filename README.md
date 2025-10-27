# Comparison of classification models 

## A fully analysis of the FICO dataset witten in python showing the performance of diferent classification models. Emphasis is also placed on the differences between supervised and unsupervised learning.

This is a final project for the Machine Learning course. It delves into the comparison of different classification models. 

The main objective of this project is to expand and solidify knowledge about different classification models in machine learning. The aim was to observe their training methods, outcomes, benefits, and drawbacks. It is worth noting that the entire project used the FICO dataset provided to us, therefore, the results may not be the same for other types of data.

## Reproduction steps

Follow these steps to reproduce the analysis of the FICO Dataset:

1. **Environment Setup:**
   - Install Python 3.8 or later.
   - Install required packages: `pip install -r requirements.txt`

2. **Data Preparation:**
   - Run the preprocessing jupyter notebook : `python data_analisys.ipynb`
   - The preprocessing jupyter notebook  will output the splitted data into the `NewData` directory which will be created automatically.
   
3. **Clasification models:**
   - Run the classification jupyter notebook : `python classification_models.ipynb`

## Dataset

The FICO dataset is an analysis of Home Equity Line of Credit (HELOC) applications made by real homeowners. A HELOC is a line of credit typically offered by a bank based on the homeowner's equity in their property. The dataset provides information from credit reports of applicants and the main task is to predict whether they will repay their HELOC account within 2 years. The dataset has been modified to facilitate the tasks required for this project.

The FICO dataset includes the following input variables:
1. ExternalRiskEstimate
2. NetFractionRevolvingBurden
3. AverageMInFile
4. MSinceOldestTradeOpen
5. PercentInstallTrades
6. NumSatisfactoryTrades
7. NumTotalTrades
8. MSinceMostRecentInqexcl7days
9. PercentTradesNeverDelq

And the output variable:
- Risk Performance: Paid as negotiated flag (12-36 months). Class variable: 0 (‘Good’) or 1 (‘Bad’).

## Structure
The NewData directory is crated automatically after running the `python data_analisys.ipynb` jupyter notebook

```
|-- Comparison of classification models
|   |--NewData
|   |   |-- X_test.csv
|   |   |-- X_train.csv
|   |   |-- Y_test.csv
|   |   |-- Y_train.csv
|   |-- classification_models.ipynb
|   |-- data_analisys.ipynb
|   |-- FICO_Dataset.csv
|   |-- README.md
|   |-- requirements.txt
|   |-- unsupervised_tools.pyrequirements.txt
```

## Modules
`data_analisys.ipynb`

Prepeparation of the data in order to achieve a good performance of the models. 
* Load the data
* Missing values detection
* Outlier detection
* Class imbalances
* Split the data
* Standarization
* Relation between variables

`classification_models.ipynb`

Analysis of the performance of the models

* Supervised Learning (KNN, logistic regression, Tree Based Methods, SVM, NN)
* Unsupervised Learning (PCA; Clustering) 

`unsupervised_tools.py`

Module provided by the subject teacher for a better representation of models, in particular, custering

## Requirements
```python
pandas==1.5.2
matplotlib==3.8.0
seaborn==0.13.0
numpy==1.26.4
scikit-learn==1.3.1
scipy==1.11.2
pydotplus==2.0.2
ipython==8.7.0
```



## Recomendations
* Run the code all at once to avoid errors although it should not be.
* Do not worry if in some cases it takes time to execute, they are very complex models and the gridsearch to do crossvalidation may take longer than desired.



Each script and notebook contains detailed comments explaining what each part of the code does.
