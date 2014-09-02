# Sample Data

## Medium Rare Format

"Medium rare" sample data contains the following columns:

| Name | Units | Description |
|------|-------|-------------|
| boardTemperature | °C | Air temperature at the circuit board (so generally warmer than the surrounding air) |
| pressure | Pa | Air pressure at the circuit board |
| blockTemperature | °C | Temperature of the aluminum sensor block |
| humidity | % | Relative humidity at the circuit board |
| crudePeriod | ADC samples | Online estimate of the period measured in ADC samples (83.2usec) |
| refinedPeriod | secs | Improved offline fit to the period (should normally use this instead of crudePeriod) |
| angle | deg | Maximum swing from dead center corresponding to offline fit of pendulum velocity |
| timestamp |  | UTC time when data was recorded in the database in ISO format, e.g. 2014-07-10T22:07:58.100Z |

## Cooked Format

The cooked format is the output from analyzing the medium rare data and contains the following columns:

| Name | Units | Description |
|------|-------|-------------|
| index |  | Sample index, starting from zero. Samples occur every second. |
| airDensity | g/km^3 | Air density variation about the mean (~1170 g/m<sup>3</sup>) |
| vaporPressure | Pa | Water vapor pressure variation about the mean (~1200 Pa) |
| temperature | °C | Pendulum temperature variation about the mean (~25°C) |
| period | us | Variation in pendulum period about the mean (~2 sec) |
| periodTrainError | us | Train error in pendulum period, with 12-hour period |
| periodResidual | us | Period variation not due to train errors or environmental variations |
| amplitude | deg | Variation in pendulum amplitude about the mean (~9.8 deg) |
| periodTrainError | deg | Train error in pendulum amplitude, with 12-hour period |
| periodResidual | deg | Amplitude variation not due to train errors or environmental variations |

The quantities above are obtained by first calculating a set of derived environmental parameters (see the table below) and then fitting the variations in pendulum period and amplitude to the sum of:
 * Gear train errors with a 12-hour period,
 * Environmental variations that are linear in the variations of the corresponding environmental parameter, and
 * Residuals that do not have a 12-hour period and do correlate linearly with environmental parameter variations.

The table below summarizes the derived environmental parameters we use for this analysis. The reason for choosing these parameters rather than the measured atmospheric pressure and relative humidity is that they should be more directly related to the physical influences on the pendulum. The measured quantities are smoothed with a 55-sec running average before they are used to calculate the derived quantities.

| Derived Parameter | Units | Derived From... | Physical Effects |
|-------------------|-------|-----------------|------------------|
| vaporPressure    | Pa    | pressure, blockTemperature | Hygroscopic expansion |
| airDensity       | g/m<sup>3</sup> | pressure, vaporPressure, blockTemperature | Buoyancy, aerodynamic drag, effective entrained mass |
| temperature      | °C | blockTemperature | Thermal expansion |

The table below summarizes the analysis results (1 us = 0.000001 sec, 1 mdeg = 0.001 deg):

| Parameter | Train Errors | Air Density | Vapor Pressure | Residuals | Noise RMS |
|-----------|--------------|-------------|----------------|-----------|-----------|
| Period    | (-1335,+669) us | +4.090 us/(g/m<sup>3</sup>) | +0.563 us/Pa | +8.876 us/°C | 5.7 us |
| Amplitude | (-240,+212) mdeg | +3.668 mdeg/(g/m<sup>3</sup>) | +1.631 mdeg/Pa | -38.967 mdeg/°C | 1.4 mdeg |

The plots below shows the corresponding fit model components. The upper two plots show one hour of gear train errors (which are actually periodic over 12 hours, not just one hour) for the period and amplitude variations, respectively. The lower two plots show the best-fit environmental variations corresponding to the linear coefficients given in the table above, as well as the residual component. Random noise has been filtered from these plots.

![](https://github.com/captainkirkby/Gears/blob/master/learn/sampleDataCooked.png)