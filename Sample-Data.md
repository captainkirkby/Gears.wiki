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
| 