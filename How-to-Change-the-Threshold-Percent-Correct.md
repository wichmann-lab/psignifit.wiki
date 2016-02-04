Psignifit usually defines the threshold as the point where the unscaled sigmoid reaches 50 %. Sometimes one wants to calculate thresholds for another percent correct level. To do so psignifit has an entry of the options struct:

    options.threshPC

By changing this value you may change the definition of the threshold for the whole analysis to another percent correct level on the unscaled sigmoid (ranging from 0 to 1). This will yield the full Bayesian analysis for another threshold level, including correct credible intervals.

However we will assume the same prior for the changed threshold as we usually do for the 50% threshold, i.e. you should be sure that the requested level lies in the range of the measured data. If you are not you should [adjust your priors](https://github.com/wichmann-lab/psignifit/wiki/Priors). 

As an example we can fit our standard example data, searching for the 90% threshold instead.

    
    data =    [...
    0.0010,   45.0000,   90.0000;...
    0.0015,   50.0000,   90.0000;...
    0.0020,   44.0000,   90.0000;...
    0.0025,   44.0000,   90.0000;...
    0.0030,   52.0000,   90.0000;...
    0.0035,   53.0000,   90.0000;...
    0.0040,   62.0000,   90.0000;...
    0.0045,   64.0000,   90.0000;...
    0.0050,   76.0000,   90.0000;...
    0.0060,   79.0000,   90.0000;...
    0.0070,   88.0000,   90.0000;...
    0.0080,   90.0000,   90.0000;...
    0.0100,   90.0000,   90.0000];
    
    options             = struct;  
    options.sigmoidName = 'norm';  
    options.expType     = '2AFC';  

    options.threshPC = 0.9;

    res = psignifit(data,options)
    
Now all inference was done with the 90% point on the unscaled sigmoid as threshold.

This is correctly marked in the plot:

[[images/ThreshPC1.png]]

Note that in 2AFC the unscaled 90% point is mapped to 95 % correct though!

Also the marginal plot is for the changed threshold now:

[[images/ThreshPC2.png]]

And the points marked here and mentioned in _res.Fit_ and _res.conf_intervals_ are all for the 90% threshold now:

    res.Fit = 
    0.0065
    0.0047
    0.0000
    0.5000
    0.0001

    res.conf_intervals =
    0.0059    0.0070
    0.0035    0.0060
    0.0002    0.0219
    0.5000    0.5000
    0.0013    0.1196


