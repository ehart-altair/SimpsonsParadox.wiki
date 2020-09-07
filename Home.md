# Welcome to the SimpsonsParadox Wiki!

## Description
This function automatically detects Simpson’s Pairs in a dataset using regression. Simpson's Pairs are pairs of independent variables where one of those variables reverses relationship with the dependent variable when conditioned on the second independent variable.

This function will also do pre-processing steps prior to checking the dataset: 

This function applies the following data pre-processing steps:
1. Excluding user-defined variables from the analysis 
2. Encoding any non-numeric variables in the data set 
3. Standardizing any continuous variables in the data
4. Binning large conditioning variables in the data

This function outputs the following Simpson's Pairs details:
1. The pair of variables with Simpson's Paradox (i.e. independent and conditioning independent variables)
2. Some of the summary statistics from the model generated for the aggregated data and disaggregated data
    * I.e. the model coefficients, p-values, odds, confidence intervals, etc.
3. A simple plot of the regression lines for the aggregated and each subgroup of the disaggregated data

If the user hasn’t specified which model type to use, the function will use logistic regression if the DV is binary and one-versus-all logistic regression if the DV is discrete but not binary. Otherwise, the function will use linear regression.  

Only pairs with pre-defined minimum correlation (between the IV and CV, and between the CV and DV) will be checked by model building. If the DV is binary, only correlation between IV and CV is checked. 

## Usage: Jupyter 
1. Download and unzip ``SimpsonsParadox-master.zip`` or use Git Bash to clone the repository.
2. Open Anaconda Prompt, navigate to this project's directory, and run the following commands:
    * `conda env create -f environment.yml`
    * `conda activate simpsons-paradox`
    * `jupyter lab` or `jupyter notebook`

## Usage: Scripts 
You can also call this function from the command line.

1. Download and unzip ``SimpsonsParadox-master.zip`` or clone the repo
2. Open a command line and navigate to the directory of this project
3. Examples for running from the command line with sample datasets are below.

## Examples

| Examples                                                                                                                                                                                                                                                                                                                                                                                                        |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `python main.py -input_file="data/SP_Data.csv" -dependent_variable="Survived" -ignore_columns "PatientId" -weighting`                                                                                                                                                                                                                                                                |
| `python main.py -input_file="data/coffee_data.csv" -dependent_variable="neuroticism" -ignore_columns "Unnamed: 0" -max_pvalue=1 -standardize`                                                                                                                                                                                                                                                     |
| `python main.py -input_file="data/small_khancademy.csv" -dependent_variable="performance" -ignore_columns "user_id" "problem_id" -bin_columns "timestamp" "solve_time" "attempts" "tspp" "session_num" "session_index" "session_length" "all_first_attempts" "signup_duration" "total_solving_time" "all_attempts" "all_problems" "all_sequences" "month" "join_month" -standardize -weighting -model=”logistic”` |
| `python main.py -input_file="data/conposcovidloc.csv" -dependent_variable="Outcome1" -ignore_columns "Row_ID" -target_category=1 -standardize -weighting`                                                                                                                                                                                                                                         |