# Current Database Format of Collections and Fields

## Fields in "datapacketmodels" Collection
| Name | Units | Description |
|------|-------|-------------|
| timestamp |  | GPS generated timestamp (UTC + leap seconds) when data was recorded in the database in ISO format, e.g. 2014-07-10T22:07:58.100Z |
| samplesSinceBoot | ADC samples | Number of ADC cycles since system boot |
| computerTimestamp |  | Computer generated UTC time when data was received by computer in ISO format, e.g. 2014-07-10T22:07:58.100Z |
| sequenceNumber |  | Swing sequence number starting from zero |
| boardTemperature | °C | Air temperature at the circuit board (so generally warmer than the surrounding air) |
| pressure | Pa | Air pressure at the circuit board |
| blockTemperature | °C | Temperature of the aluminum sensor block |
| humidity | % | Relative humidity at the circuit board |
| irLevel |  | Unused |
| crudePeriod | ADC samples | Online estimate of the period measured in ADC samples (83.2usec) |
| angle | deg | Maximum swing from dead center corresponding to offline fit of pendulum velocity |
| height | fraction of 1024 | Measures how high the pendulum's swing is |
| refinedPeriod | secs | Improved offline fit to the period (should normally use this instead of crudePeriod) |


## Fields in "rawdatamodels" Collection
| Name | Units | Description |
|------|-------|-------------|
| timestamp |  | GPS generated timestamp (UTC + leap seconds) when data was recorded in the database in ISO format, e.g. 2014-07-10T22:07:58.100Z |
| sequenceNumber |  | Swing sequence number starting from zero |
| raw | Array | Array containing swing data |
