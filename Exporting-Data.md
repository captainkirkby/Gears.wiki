Copied from an email to Martin on 8/4/16.

# How to export data from the database

Regarding creating your own plots (like the ones I did of the swings in the previous email), the process is straightforward from the command line.

This command run on the Timer Server exports data from the database to CSV:

`workshop@TimerServer:~$ mongoexport --db TickTock --collection datapacketmodels --fields timestamp,refinedPeriod --query '{timestamp:{$gt:new Date(1446336000000), $lt:new Date(1446422400000)}}' --csv -o export11.28.15.csv`

## To break this command's many options down...
1. `--db TickTock` selects the database.  There is only one database, so leave this be.

2. `--collection datapacketmodels` selects the collection/table.  For environmental data select "datapacketmodels" and for swing data select "rawdatamodels"

3. `--fields timestamp,refinedPeriod` selects which fields/columns to export.  Available fields are timestamp, samplesSinceBoot, computerTimestamp, sequenceNumber, boardTemperature, pressure, blockTemperature, humidity, irLevel, crudePeriod, height, angle, and refinedPeriod.  For info on each field, see [the database format page](https://github.com/captainkirkby/Gears/wiki/Database-Format)

4. `--query '{timestamp:{$gt:new Date(1446336000000), $lt:new Date(1446422400000)}}'` selects the time range in milliseconds since the Unix Epoch as per [this website](https://currentmillis.com)

5. `--csv` outputs in CSV format

6. `-o export11.28.15.csv` sets output filename