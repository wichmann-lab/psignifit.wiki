First [install](https://github.com/wichmann-lab/psignifit/wiki/Install) the toolbox. After successful installation of psignifit 4 you can fit psychometric functions as follows:

As usually in python you first need to import the necessary packages. Here we import numpy for array handling and psignifit.

    import numpy as np
    import psignifit as ps

Your data for each psychometric function should be formatted as a _nx3 matrix (stimulus level | nCorrect | ntotal)_. It should look something like this example dataset:

    data = np.array([[0.0010,   45.0000,   90.0000],
                 [0.0015,   50.0000,   90.0000],
                 [0.0020,   44.0000,   90.0000],
                 [0.0025,   44.0000,   90.0000],
                 [0.0030,   52.0000,   90.0000],
                 [0.0035,   53.0000,   90.0000],
                 [0.0040,   62.0000,   90.0000],
                 [0.0045,   64.0000,   90.0000],
                 [0.0050,   76.0000,   90.0000],
                 [0.0060,   79.0000,   90.0000],
                 [0.0070,   88.0000,   90.0000],
                 [0.0080,   90.0000,   90.0000],
                 [0.0100,   90.0000,   90.0000]]);

Second, you need a dictionary which allows you to change options for the fitting process. (The name of the dictionary does not matter; you may name it however you like.)  
    
    options             = dict();   # initialize as an empty dictionary

You can set the different options with lines of the form options['field']:  

    options['sigmoidName'] = 'norm';   # choose a cumulative Gauss as the sigmoid  
    options['expType']     = '2AFC';   # choose 2-AFC as the experiment type  
                                       # this sets the guessing rate to .5 (fixed) and  
                                       # fits the rest of the parameters  

BTW: Apart from the _nAFC_ (2AFC, 3AFC, ... ) we provide two other options for _expType_: First _'YesNo'_ which enables a free upper and lower Asymptote and, second, _'equalAsymptote'_, which assumes that the upper and the lower asymptote are equal. You find a more detailed description of the types [here](https://github.com/wichmann-lab/psignifit/wiki/Experiment-Types).


With those ingredients a simple call to psignifit will fit your function: 
    
    result = ps.psignifit(data,options);

You can find a complete list of the possible options [here](https://github.com/wichmann-lab/psignifit/wiki/the-options-struct).

_result_ is a dictionary which contains all information obtained from fitting your data. Perhaps of primary interest are the fit and the confidence intervals:

    result['Fit']
    result['conf_intervals']

This gives you the basic result of your fit. The five values reported are:

1. the _threshold_
2. the _width_ (difference between the 95 and the 5 percent point of the unscaled sigmoid)
3. _lambda_, the upper asymptote/lapse rate
4. _gamma_, the lower asymptote/guess rate
5. _eta_, scaling the extra variance introduced (a value near zero indicates your data to be basically binomially distributed, whereas values near one indicate severely overdispersed data)

We provide some basic plotting of the psychometric function and the posterior with the [plotting functions](https://github.com/wichmann-lab/python-psignifit/wiki/Plot-Functions).

For example, running 

    ps.plot.plotPsych(result)

plots the psychometric function given the data and options as provided and set above:

[[images/demo_001_1.png]]

