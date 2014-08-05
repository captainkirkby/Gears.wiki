# Sample Data

## Data Format Description

The 'medium rare' sample data contains the following columns:

| Name | Units | Description |
|------|-------|-------------|
| boardTemperature | degC | Air temperature at the circuit board (so generally warmer than the surrounding air) |
| pressure | Pa | Air pressure at the circuit board |
| blockTemperature | degC | Temperature of the aluminum sensor block |
| humidity | % | Relative humidity at the circuit board |
| crudePeriod | ADC samples | Online estimate of the period measured in ADC samples (83.2usec) |
| refinedPeriod | secs | Improved offline fit to the period |
| angle | deg | Maximum swing from dead center corresponding to offline fit of pendulum velocity |
| timestamp |  | UTC time when data was recorded in the database |