We define a Simpson's pair as any pair of independent variables (i.e. any variable in the data set that is not the dependent variable), where, the relationship between one of the independent variables and the dependent variable reverses when conditioned on the other independent variable. We use the following terminology to refer to these relationships:
* Dependent Variable (DV): The variable in the data set that we want to predict / study
* Independent Variable (IV): A variable in the data set that we want to predict the DV with
* Conditioning Variable (CV): A variable in the data set that we want to condition the IV and DV on
* Dis-aggregation: The conditioning of the data into subgroups
* Simpson's Pairs: Pairs of IVs and CVs, where the IV reverses relationship with the DV when disaggregated by the CV

Many of this terminology is borrowed from the _Can you Trust the Trend: Discovering Simpson's Paradoxes in Social Data_ paper: https://arxiv.org/abs/1801.04385

This paper also “identifies two necessary conditions for the paradox to occur: (1) the independent and conditioning variables are correlated and (2) the value of the outcome variable differs within conditioning subgroups”. We try to implement these necessary conditions by excluding any candidate pairs that have little to no correlation. Specifically, only pairs with pre-defined minimum correlation between the IV and CV, and between the CV and DV will be checked for Simpson's Paradox by model building. And if the DV is binary, then only correlation between IV and CV is checked. 