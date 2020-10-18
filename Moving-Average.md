Moving Average (MA) takes the mean of several historical observations to predict future values. The forecaster uses data from the current period to previous N observation depending on the window width. The varying pattern in the time series data affects the width of the window and the amount of smoothing required to make predictions.

### Forecast equation for MA:
<code>
forecast<sub>t+k</sub> = (W<sub>t-1</sub> + W<sub>t-2</sub> + W<sub>t-3</sub> + .... W<sub>t-n</sub>) /N
</code>

### Grammar for MA:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Grammar%20Images/smas.png"> </p>

The grammar for Moving Average is shown in where _**<window_var>**_ generates the width of the window and _**<lag_var>**_ generates the lag in time series which is implemented using the shift function provided in Python’s Pandas library to forecast by substituting parameters in the above equation. 


### Sample Derivation Tree:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Derivation%20Trees/derivation%20tree%20ma-1.png" height="450" width="400" align="center"></p>

### Executing MA ( Please ensure that you are in src folder)

`python ponyge.py --parameters gets/sma.txt`

By default it runs on _Daily Waste Generated_ dataset. Command to run on the custom dataset:

`python ponyge.py --parameters gets/sma.txt --dataset_train path_to_traindataset --dataset_test path_to_testdataset`.