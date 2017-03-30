Psignifit returns the fitted psychometric function as a _struct_, which contains all results and information about the settings of psignifit used. Here we list all properties contained in the result structure and explain them shortly. To create an example _result struct_ simply run _demo_001_ or follow the instructions in ["Basic Usage"](https://github.com/wichmann-lab/psignifit/wiki/Basic-Usage).

***

**res.Fit = the fitted parameter of the psychometric function**

Which kind of fit was performed is determined by the options you set. It might be mean, median or MAP. The order of reported parameters is: [_threshold,width,lambda,gamma,eta_]

***

**res.conf_Intervals = confidence intervals for the fit**

The credible intervals for the 5 parameters. Again the order of reported parameters is  [_threshold,width,lambda,gamma,eta_]. Along the third dimension you find this credible intervals for the different confidence levels as set in _options.confP_. 

***

**res.data = data used for the fit**

The array used as data input for psignifit (after [Pooling](https://github.com/wichmann-lab/psignifit/wiki/Pooling-Utility))

***

**res.options = the options struct used for the fit**

contains all options set for the fit including automatically set values.

***

**res.timestamp = when psignifit was run**

***

**res.Posterior = posterior density at the gridpoints**

normalized Posterior density evaluated at the final gridpoints.

***

**res.weight = integration weight for each gridpoint**
This is the measure of parameter space each gridpoint "speaks for". This is needed for the numerical integration.

***

**res.X1D = positions of the gridpoints on the 5 dimensions**
A cell array containing a vector for each dimension. The order is [_threshold,width,lambda,gamma,eta_] as everywhere else.

***

**res.marginals   = marginal densities for the 5 parameters**

**res.marginalsX  = positions of the marginal evaluations**

**res.marginalsW  = integration weight for each gridpoint**

Used together these three represent the marginal posterior distributions. _res.marginals_ contains the marginal posterior density, _res.marginalsX_ the positions of the gridpoints and _res.marginalsW_ the measure of each point.


***

**res.logPmax, res.integral = normalization constants**

The maximal log-likelihood which is subtracted prior to computing the exponential to avoid numerical problems and the integral over the likelihood across the parameter space, used for normalizing into a probability.

The normalizing constant thus is 

    exp(res.logPmax)*res.integral

Which will typically be 0 up to numerical precision, which is why we subtract _res.logPmax_ before converting from log-likelihood to likelihood.