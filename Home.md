# Welcome to the SimpsonsParadox wiki!

## Description

This function will automatically detect Simpson’s pairs (i.e. pairs of independent and conditioning variables) in a dataset with a pre-defined DV using regression models. If the user hasn’t specified which model type to use, the function will use logistic regression if the DV is binary and one-versus-all logistic regression if the DV is but not binary. Otherwise, the function will use linear regression. 

This function will also do pre-processing steps prior to checking the dataset:
1.	Removing user-defined irrelevant columns from the analysis
2.	Encoding any non-numeric columns (i.e. string or Boolean data types)
3.	Standardizing any non-discrete columns (i.e. columns with more than 10 categories)
4.	Binning large conditioning variables if the user hasn’t specified any to bin

Only pairs with pre-defined minimum correlation (between the IV and CV, and between the CV and DV) will be checked by model building. If the DV is binary, only correlation between IV and CV is checked.

## Usage: Jupyter 

1.	Unzip simpsons_paradox.zip
2.	Open Anaconda Prompt and run the following commands:
* `cd simpsons_paradox`
* `conda env create -f environment.yml`
* `conda activate simpsons-paradox`
* `jupyter lab` or `jupyter notebook`

## Usage: Scripts 

1.	Unzip simpsons_paradox.zip
2.	Open Anaconda Prompt and run the following commands:
* `cd simpsons_paradox`
* `conda env create -f environment.yml`
* `conda activate simpsons-paradox`
3.	Examples for running from the command line with sample datasets:
* `python main.py -input_file="data/SP_Data.csv" -dependent_variable="Survived" -ignore_columns "PatientId" -bin_columns "" -standardize -weighting`
* `python main.py -input_file="data/coffee_data.csv" -dependent_variable="neuroticism" -ignore_columns "Unnamed: 0" -max_pvalue=1 -bin_columns "" -standardize`
