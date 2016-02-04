## obtaining threshold values 
For comparison to other estimation techniques we provide functions to calculate thresholds at any given percent correct. 

The first function is _getThreshold(result, pCorrect, unscaled)_. It calculates the threshold of the function fit in result with **pCorrect** proportion correct. _Unscaled** toggles, whether you refer to the _pCorrect_ obtained in the experiment (default), or to the percent correct on the original function unscaled by guessing and lapse rate.

For example: This call will find the value at which our function reaches 90% correct:
    
    getThreshold(res,0.9)


A use case for the unscaled case might be to find the threshold for the middle of the psychometric function independent of the guessing and lapse rate:

    getThreshold(res,0.5,1)

, which is exactly the definition of the threshold we use in the fitting.

The function also computes worst case credible intervals for the threshold. 

    [threshold,CI] = getThreshold(res,0.5,1)

The credible intervals are for the confidence levels given for your function fit.  The credible intervals calculated by this function are very conservative, when you move far away from the original threshold, as we simply assume the worst case for all other parameters instead of averaging over the values correctly.

## Obtaining slope values
We also provide two functions to calculate the slope of the psychometric function from the fits. These functions provide no credible intervals.

    getSlope(res,stimLevel)

will calculate the slope at a given stimulus level. 

For example: 

    getSlope(res,0.006)

will yield the slope at 0.006.

***

    getSlopePC(res,pCorrect,unscaled)

will calculate the slope at a given percent correct.

For example: 

    getSlopePC(res,0.6)

will yield the slope at the value where the psychometric function reaches 60% correct.

***

As for the _getThreshold_ function, the unscaled option allows you to specify the percent correct on the unscaled sigmoid instead. 

For example we can calculate the slope at the midpoint of the psychometric function using:

    getSlopePC(res,0.5,1)
