Holts’ Exponential Smoothing (HES) or Double Exponential Smoothing extends the concept of Simple Exponential Smoothing (SES) to capture trend along with level in the time series data to predict future values assuming there is no seasonality component in series 

### Forecast equation for SES:


<code>
level<sub>t</sub> = level<sub>t-1</sub>  + trend<sub>t-1</sub>  + (alpha) * (observed<sub>t-1</sub>  - level<sub>t-1</sub>  - trend<sub>t-1</sub>)
</code>

\
<code>
trend<sub>t</sub>  = trend<sub>t-1</sub>  + beta *(level<sub>t</sub>  - level<sub>t-1</sub>  - trend<sub>t-1</sub> )
</code>
\

<code>
forecast<sub>t+k</sub>  = level<sub>t</sub>  + trend<sub>t</sub> 
</code>


### Grammar for HES:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Grammar%20Images/des.png"> </p>

The level is the forecast of the value in the series, which is controlled by the parameter _**alpha**_. While the trend is expected growth in the series, controlled by another parameter _**beta**_, the smoothing constant for trend. The generated optimal parameters for alpha, beta
and step are derived through _**alpha_var**_, _**beta_var**_ and _**step_var**_ which is then substituted in the equation for forecasting using HES. In HES, the value of _**gamma **_is substituted as zero, since it assumes there is no seasonality.


### Sample Derivation Tree:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Derivation%20Trees/derivation%20tree%20DES-1.png" height="450" width="400" align="center"></p>

### Executing HES (Please make sure that you are in src folder)

`python ponyge.py --parameters gets/des.txt`

By default it runs on _Daily Waste Generated_ dataset. Command to run on the custom dataset:

`python ponyge.py --parameters gets/des.txt --dataset_train path_to_traindataset --dataset_test path_to_testdataset`.