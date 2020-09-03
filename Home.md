# Welcome to the SimpsonsParadox wiki!
# SimpsonsParadox: Automatic Simpson's Paradox Detector

This function will automatically detect Simpson’s pairs (i.e. pairs of independent and conditioning variables) in a dataset with a pre-defined DV using regression models. If the user hasn’t specified which model type to use, the function will use logistic regression if the DV is binary and one-versus-all logistic regression if the DV is discrete but not binary. Otherwise, the function will use linear regression.  

This function will also do pre-processing steps prior to checking the dataset: 

1. Removing user-defined irrelevant columns from the analysis 
2. Encoding any non-numeric columns (i.e. string or Boolean data types) 
3. Standardizing any non-discrete columns (i.e. columns with more than 10 categories) 
4. Binning large conditioning variables if the user hasn’t specified any to bin 

Only pairs with pre-defined minimum correlation (between the IV and CV, and between the CV and DV) will be checked by model building. If the DV is binary, only correlation between IV and CV is checked. 

Based on the set parameters, this function can output the following:
1. The title of the pair of variables (i.e. the independent variable and the conditioning variable)
2. Some summary statistics from the model generated for the aggregated and dis-aggregated data (the coefficients, p-values, odds confidence intervals, bin sizes, etc.)
3. A simple plot of the trend lines for comparing trends in the aggregated versus dis-aggregated data, and among subgroups in the dis-aggregated data

## Usage: Jupyter 
1.	Download and unzip ``SimpsonsParadox-master.zip`` or use Git Bash to clone the repo.
2.	Open Anaconda Prompt, navigate to the directory of this project, and run the following commands:
* `conda env create -f environment.yml`
* `conda activate simpsons-paradox`
* `jupyter lab` or `jupyter notebook`

## Usage: Scripts 
You can also call this function from the command line.

1.	Download and unzip ``SimpsonsParadox-master.zip`` or use Git Bash to clone the repo.
2.	Open Anaconda Prompt, navigate to the directory of this project, and run the following commands:
* `conda env create -f environment.yml`
* `conda activate simpsons-paradox`
3. Examples for running from the command line with sample datasets:

| Examples                                                                                                                                                                                                                                                                                                                                                                                                        |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `python main.py -input_file="data/SP_Data.csv" -dependent_variable="Survived" -ignore_columns "PatientId" -weighting`                                                                                                                                                                                                                                                                |
| `python main.py -input_file="data/coffee_data.csv" -dependent_variable="neuroticism" -ignore_columns "Unnamed: 0" -max_pvalue=1 -standardize`                                                                                                                                                                                                                                                     |
| `python main.py -input_file="data/small_khancademy.csv" -dependent_variable="performance" -ignore_columns "user_id" "problem_id" -bin_columns "timestamp" "solve_time" "attempts" "tspp" "session_num" "session_index" "session_length" "all_first_attempts" "signup_duration" "total_solving_time" "all_attempts" "all_problems" "all_sequences" "month" "join_month" -standardize -weighting -model=”logistic”` |
| `python main.py -input_file="data/conposcovidloc.csv" -dependent_variable="Outcome1" -ignore_columns "Row_ID" -target_category=1 -standardize -weighting`                                                                                                                                                                                                                                         |