### Phishing Email Dectection with Machine Learning
This repository is the final project for Simon Fraser University's CMPT 353: Computational Data Science (Fall 2025) by Sean Yoon and Anthony Trieu

The aim of our project is to use the data from an ongoing Kaggle contest to determine:

How accurately can a machine learning model distinguish between phishing and legitimate emails

This project uses machine learning techniques to detect phishing emails by leveraging a dataset from Kaggle. 
The repository contains Jupyter notebooks that cover the entire pipeline—from data ingestion and preprocessing, 
through feature engineering and model training, to evaluation and ensemble methods. 
The main goal is to improve detection accuracy by combining text-based features (using TF-IDF) with additional engineered features
such as email body length, sender domain encoding, and URL count/extraction.

Null Hypothesis: A machine learning model cannot properly distinguish between phishing and legitimate emails

Alternate Hypothesis: A machine learning model CAN properly distinguish between phishing and legitimate emails

### Prerequisites
- Python 3.10+
- Jupyter Notebook or JupyterLab
- Phishing email (make this a hyperlink) https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset : Our downloaded files from the kaggle contest.
- Necessary in running 353.ipynb.
- CEAS_08.csv, Nigerian_Fraud.csv, Enron.csv, Ling.csv, Nazario.csv, SpamAssasin.csv

You will also need these Python packages (they can be installed via pip or conda):
- pandas
- numpy
- scikit-learn
- nltk
- seaborn
- matplotlib
- lightgbm

### Running the Project
Open the command prompt and navigate to the directory with the project files. Start the command "jupyter notebook". 
Run the cells sequentially to execute the code from data preparation to model evaluation. 
Make sure all necessary files are in place before running the notebook.

### Authors
Sean Yoon - shy13@sfu.ca/ Put github hyperlink
Anthony Trieu - ata99@sfu.ca/ Put github hyperlink

### Acknowledgements
- README template adapated from https://gist.github.com/PurpleBooth/109311bb0361f32d87a2
- Email data from kaggle (https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset) <- Make into hyperlink







