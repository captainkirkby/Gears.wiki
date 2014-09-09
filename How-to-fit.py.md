# Fit.py

Before running fit.py make sure you have all the proper modules installed!  Fit uses iMinuit, scipy, and numpy.  See the Server Configuration wiki page for more info.

### Using Physical Model:
`./fit.py --replay filename.dat --show-plots --physical`

### Using Template:
`./fit.py --replay filename.dat --show-plots --load-template template.dat`

### Creating Template:
`./fit.py --replay filename.dat --save-template template.dat`

### From Database:
```./fit.py --from-db```
which is short for
```./fit.py --from-db --save-template template.dat --db-name TickTock --collection-name datapacketmodels --fetch-limit 100 --mongo-port 27017```

If some of the data is bad or the file is very large, you can pass in the option  --max-frames and specify a number of frames to use.