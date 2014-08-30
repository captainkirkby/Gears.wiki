# GPS Measurements

After crossing the TX/RX lines in the DB9 cable and talking with the GPS, it started outputting useful data to the microcontroller, which then fed the data to my laptop.  The only information we're really interested in is GPS health and GPS time.

It is also, however, outputting positioning data.  Taking a look at it shows a latitude-longitude coordinate of 33.63991001435055, -117.83569342296629.  Almost exactly where our antenna is mounted.

![screenshot](https://cloud.githubusercontent.com/assets/3489773/4098129/3a85a352-3002-11e4-8a25-e75d8c20b357.png)

Looking at the altitude data is a little trickier.  GPS uses an ellipsoidal representation of the earth to define an altitude of zero, while the US uses a geoidal representation (mean sea level) to define zero.

The altitude coming from the GPS is 31.79544955212623m.  Converting to a geoid height using this [utility](http://geographiclib.sourceforge.net/cgi-bin/GeoidEval) yields a height of 66.71944955212624m.  Which is close to the reported elevation of 57.9m, but not as precise as the latitude-longitude information.