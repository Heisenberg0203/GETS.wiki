Simple Exponential Smoothing (SES) applies a weighted average to historical observations to forecast values in future while assuming there is no trend and seasonality in time series.

### Forecast equation for SES:
```
levelt = levelt-1 + (alpha) * (observedt-1 - levelt- 1) 

forecastt + k = levelt 
```

### Grammar for SES:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Grammar%20Images/ses.png"> </p>

The smoothing of level in a series is controlled by parameter _**alpha**_, which is evolved using the above grammar to minimise the forecast error. The value of _**alpha**_ and _**lag**_ is derived through _**alpha_var**_ and _**step_var**_ which is then substituted in the above equation. In SES, the value of beta and gamma is substituted as zero, since it assumes there is no trend and seasonality.
### Sample Derivation Tree:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Derivation%20Trees/derivation%20tree%20SES-1.png" height="450" width="400" align="center"></p>

### Executing SES ( Please make sure that you are in src folder)

`python ponyge.py --parameters gets/ses.txt`

By default it runs on _Daily Waste Generated_ dataset. Command to run on the custom dataset:

`python ponyge.py --parameters gets/ses.txt --dataset_train path_to_traindataset --dataset_test path_to_testdataset`.
