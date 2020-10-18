Autoregressive Time Series Forecasting is a type of regression model which is used to predict a variable based on a linear combination of input values.

### Forecast equation for Auto_Regression (AR):
<code >
X<sub>t</sub> = B<sub>0</sub> + B<sub>1</sub>* X<sub>t-1</sub> + B<sub>2</sub>* X<sub>t-2</sub>+ .... + + B<sub>N</sub>* X<sub>t-N</sub>
</code>



### Grammar for AR:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Grammar%20Images/ar.png"> </p>

This grammar generates values for each of <intercept>, <constant> and <lag>. The <intercept> generates a value which is not a function of time while <constant> derives smoothing coefficients for lag variables ranging between -1 to 1. The <lag> variable is the input value to the forecaster as a function of time.
### Sample Derivation Tree:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Derivation%20Trees/derivation%20tree%20AR-1.png" height="450" width="400" align="center"></p>

### Executing AR (Please make sure that you are in src folder)
 
`python ponyge.py --parameters gets/ar.txt`

By default it runs on _Daily Waste Generated_ dataset. Command to run on the custom dataset:

`python ponyge.py --parameters gets/ar.txt --dataset_train path_to_traindataset --dataset_test path_to_testdataset`.

> Please make sure that your dataset has rows more than 365, or else it will derive relation with itself. If the dataset doesn't contain more than 365 instances, please change the lag variable in grammar file to avoid wrong inferences.