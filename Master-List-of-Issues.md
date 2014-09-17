# Master List of Issues
_September 17, 2014_

## Infrastructure
* Domain name for internet access to server (testing with local tunnel.me)
* Start logger and server automatically on server boot (testing)
* Automated procedure for software and firmware updates
* Protected remote access to server command line (testing with UCI server)
* Automatic thinning of IR waveforms stored in db after some elapsed time, to conserve disk space

## Hardware
* Install and test the new wider fingers (received 9-Sep-14)
* Build air current shield surrounding pendulum
* Design and fabricate positionable and insulated sensor block
* Address custom circuit issues [listed here](https://github.com/dkirkby/ticktock/wiki/Punchlist)
* Update PCB design and order new PCBs and components
* Fabricate and test new PCBs

## Microcontroller Software
* Enlarge buffer to hold wider fingers
* Implement RS232 GPSDO communications to get timestamp health (closed in [#10](../issues/10))
* Use GPSDO 1PPS to sync ADC clock to GPS time (closed in [#10](../issues/10))

## Node
* Separate Data Logger and Web Server (testing)

    ### Data Logger
    * Fix potential averaging problem
    * Accept acceleration and effective length from fit

    ### Web Server
    * Zoom, Pan through data
    * Implement start keyword
    * Include analysis tools alongside data browsing
    * Fix --no-serial hanging problem (fixed?)
    * Retemplate data automatically during runs when needed (closed in [#18](../issues/18))

## Analysis
* Document self heating
* Document amplitude lock-in
* Make retemplating more flexible (closed in [#16](../issues/16))
* Integrate linear regression with web server
* Fit for acceleration and effective length
* Compare observed environmental variations with physical model predictions