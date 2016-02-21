In psignifit 4 we chose to re-parametrized all sigmoids to the common parameter space spanned by threshold and width. To compare these parameters to values from the literature, older fits, etc. we provide a function transforming our parameters to the common standard parametrizations. It is called _getStandardParameters_ and requires a parameter vector and the name of a sigmoid for the transformation.

For example the following call transforms the _threshold = 1_ and _width = 1_ sigmoid into the parameters of a cumulative Gaussian, e.g. mean and standard deviation of the Gaussian:

    getStandardParameters([1,1,.02,.5,0],'gauss')

And this call transforms it to the _alpha_ and _beta_ parameters of a Weibull function:

    getStandardParameters([1,1,.02,.5,0],'Weibull')

For convenience you may also simply pass the _result_ struct obtained from the fitting procedure to _getStandardParameters_ to find the parameter value of a fit to the fitted sigmoid:

    getStandardParameters(result)