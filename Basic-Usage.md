First [install](https://github.com/wichmann-lab/psignifit/wiki/Install) the toolbox. When you did so, you can fit psychometric functions as follows:

Get your data for each psychometric function in the form of a _nx3 matrix (stimulus level | nCorrect | ntotal)_. When you are done it should look something like this:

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

Next you need a struct which allows you to change options for the fitting process. (The name of the struct does not matter; you may name it however you like.)  
    
    options             = struct;   % initialize as an empty struct

Now you can set the different options with lines of the form [name].[field] as in the following lines:  

    options.sigmoidName = 'norm';   % choose a cumulative Gauss as the sigmoid  
    options.expType     = '2AFC';   % choose 2-AFC as the experiment type  
                                    % this sets the guessing rate to .5 (fixed) and  
                                    % fits the rest of the parameters  

BTW: The other two options for _expType_ are _'YesNo'_ which enables a free upper and lower Asymptote and _'equalAsymptote'_, which assumes that the upper and the lower asymptote are equal. You find a more detailed description of the types [here](https://github.com/wichmann-lab/psignifit/wiki/Experiment-Types).


With those ingredients a simple call to psignifit will fit your function: 
    
    result = psignifit(data,options);

You can find a list of the [possible options](https://github.com/wichmann-lab/psignifit/wiki/the-options-struct) here in the wiki.

_result_ is now a struct which contains all information obtained from fitting your data. The fit and the confidence intervals are found in

    result.Fit
    result.conf_intervals

This gives you the basic result of your fit. The five values reported are:

1. the _threshold_
2. the _width_ (difference between the 95 and the 5 percent point of the unscaled sigmoid)
3. _lambda_, the upper asymptote/lapse rate
4. _gamma_, the lower asymptote/guess rate
5. _eta_, scaling the extra variance introduced

You can also do some basic plotting of the psychometric function and the posterior with the [plotting functions](https://github.com/wichmann-lab/psignifit/wiki/Plot-Functions).

For example running 

    plotPsych(result)

should plot the psychometric function we fit in this first introduction:

[[images/demo_001_1.png]]

