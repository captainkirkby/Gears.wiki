# Master List of Issues
_August 28, 2014_

## Hardware
* Regulate the 5V supply to board
* Order a new silkscreened printed circuit board
* Machine the new wider fingers
* Machine a height-adjustable, insulated sensor block (to get a reproducible IR level)

## Microcontroller Software
* Enlarge buffer to hold wider fingers
* Implement RS232 GPS communications to get GPS timestamping and GPS health monitoring
* Use 1PPS to sync to GPS time

## Node
* Separate Data Logger and Web Server
* Start logger and server automatically on boot

    ### Data Logger
    * Fix potential averaging problem
    * Accept acceleration and effective length from fit

    ### Web Server
    * Zoom, Pan through data
    * Include analysis tools alongside data browsing
    * Add an page that allows the user to do a software update
    * Fix --no-serial hanging problem
    * Retemplate data during runs when needed

## Analysis
* Document self heating
* Document amplitude lock-in
* Make retemplating more flexible
* Integrate linear regression with web server
* Fit for acceleration and effective length
* Compare findings with Trinity Clock model prediction

