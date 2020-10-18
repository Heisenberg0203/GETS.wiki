Holts’ Winter Exponential Smoothing (HWES) or Triple Exponential Smoothing (TES) is a robust model which captures level and trend along with seasonality component.

### Forecast equation for HWES:


<code>
level<sub>t</sub> = level<sub>t-1</sub>  + trend<sub>t-1</sub>  + (alpha) * (observed<sub>t-1</sub>  - level<sub>t-1</sub>  - trend<sub>t-1</sub> - season<sub>t-m</sub>)
</code>

\
<code>
trend<sub>t</sub>  = trend<sub>t-1</sub>  + beta *(level<sub>t</sub>  - level<sub>t-1</sub>  - trend<sub>t-1</sub> )
</code>

<code>
season<sub>t</sub> = season<sub>t-m</sub> + gamma*(observed<sub>t-1</sub> -level<sub>t-1</sub> - season<sub>t-m</sub>)
</code>

\
<code>
forecast<sub>t+k</sub>  = level<sub>t</sub>  + trend<sub>t</sub> 
</code>


### Grammar for HES:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Grammar%20Images/tes.png"> </p>

As discussed in HES (https://github.com/Heisenberg0203/GETS/wiki/Holt's-Exponential-Smoothing) _**alpha**_ and _**beta**_ controls the smoothing of level and trend respectively while _**gamma**_ is the smoothing factor for seasonality over a period of time. This requires evolving five parameters, mainly _**alpha**_, _**beta**_, _**gamma**_, _**period_of_seasonality**_ and _**step**_ which are substituted in the above equation to make forecast using HWES.


### Sample Derivation Tree:
<p align="center">
<img src="https://github.com/Heisenberg0203/GETS/blob/master/Images/Final%20Derivation%20Trees/derivation%20tree%20TES-1.png" height="450" width="400" align="center"></p>

### Executing HES ( Please make sure that you are in src folder)

`python ponyge.py --parameters gets/tes.txt`

By default it runs on _Daily Waste Generated_ dataset. Command to run on the custom dataset:

`python ponyge.py --parameters gets/tes.txt --dataset_train path_to_traindataset --dataset_test path_to_testdataset`.