For forced-choice experiments it may be useful to check whether the observers are biased, i.e. whether they treat the two alternative answers differently: The may have a bias for the first or the second interval (in 2IFC) or the left versus right (or top versus bottom) part of the screen (in 2AFC). To facilitate such checks we provide a function _biasAna(data1,data2,options)_, which we demonstrate on this page. This explanation can also be found in demo_006 where we include the datasets to run the code.

In the background this function calculates fits with changed priors on the guessing and lapse rate, to leave the guessing rate free with only a weak prior (_beta_(2,2)) to be near 0.5. To allow this in the fitting we have to constrain the lapse rate to the range [0,0.1] leaving the range [0,0.9] for the guessing rate.

To use the function we first have to separate our dataset to produce two separate datasets for the two alternatives (i.e. for signal in first interval vs. signal in second interval; signal left vs. signal right, etc.)

For demonstration purposes we produced different pairs of datasets, which combine to our standard test dataset (see [Basic Usage](https://github.com/wichmann-lab/psignifit/wiki/Basic-Usage)). In the demo _data11_ and _data12_, _data21_ and _data22_, and _data31_ and _data32_ are a pair each. Then we can explore whether our different pairs show biased behaviour:

***

We start with the first pair of data:

    biasAna(data11,data12,options)

This command will open a figure, which contains plots for the first dataset alone (red), for the second dataset alone (blue) and for the combined dataset (black):

[[images/demo_006_2.png]]

The top plot shows the three psychometric functions, which for the first split of the data lie neatly on top of each other, graphically suggesting that the psychometric functions obtained for the two intervals are very similar and that no strong biases are present ("chi-by-eye").

Below we provide the posterior marginal plots for the threshold, width, lapse rate and guessing rate. These plots are diagnostic which aspects of the psychometric function changed between intervals.  For our first example these plots all confirm the visual impression obtained from the first plot. It seems neither of the parameters has changed much. 

***

Next, we check our second split of data:

    biasAna(data21,data22,options)

[[images/demo_006_3.png]]

In this case there seems to be very strong "finger bias", i.e. the observer is much better at guessing in one than in the other part of the data, or, phrased differently: When in doubt this observer pressed the button corresponding to the first interval. This can happen, when observer do not guess the two intervals with equal probability. 

This bias can be seen directly in the fitted psychometric functions, but also in the marginal distributions. These show that the guessing rate _gamma_ is very different for the two passed datasets, while the other parameters are still consistent.

As this kind of bias leads to relatively undisturbed inference for _threshold_ and _width_, the estimates from the original function are very likely still usable.

***

Now we have a look at our third splitting:

    biasAna(data31,data32,options)

[[images/demo_006_4.png]]

In this case the guessing rate does not seem to differ between intervals, but the psychometric functions are shifted, i.e. the task was easier in one than in the other case. 

This can be observed in the plotted functions again or by observing that the posterior clearly favours different _thresholds_ for the two parts of the data. 

If this type of bias occurs one should be careful in interpreting the results, as it seems that the two allegedly equal parts of the experiment would not yield equal results. Also the _width_ estimate of the combined function will not be the _width_ of the two functions in the two intervals, contaminating this measure as well.

***

## Summary
Use these plots to find if the psychometric functions for the two alternatives in 2IFC or 2AFC differ. This allows to find the relatively harmless biases in the guessing of observers and the much difficult to interpret and deal with "true performance" biases. 

This is especially important as all biases we demonstrated here cannot be detected by looking at the combined psychometric function alone. **The combined function is the same for all three examples shown here!**