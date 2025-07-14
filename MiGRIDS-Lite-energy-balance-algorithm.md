The full energy balance algorithm is based around the battery and run in two primary steps:

1. Calculation of the spinning reserve capacity limits of the diesel generator(s) with battery support based on the resource and load.
1. "Time shifting" of excess energy from the resource from the current time step into the battery to be used later.

When the model is calculated in resource offset mode, the battery characteristics is set to 0. When calculating in diesel-only mode, both the resource and battery characteristics are set to 0.

## 1. Spinning Reserve Calculation


## 2. Time Shifting Calculation