As we re-parametrized all sigmoids to the common parameter space spanned by threshold and width. To compare those parameters to values from the literature, older fits, etc. we provide a function which transforms our parameters to more common parametrizations. It is called _getStandardParameters_ and requires a parameter vector and the name of a sigmoid for the transformation.

For example this call transforms the threshold and _width = 1_ sigmoid into the parameters of a cumulative Gaussian, e.g. mean and standard deviation of the Gaussian:

    getStandardParameters([1,1,.02,.5,0],'gauss')

And this call transforms it to the _alpha_ and _beta_ parameters of a Weibull function:

    getStandardParameters([1,1,.02,.5,0],'Weibull')

To find the parameter value of a fit you may also simply pass the _result_ struct obtained from the fitting procedure:

    getStandardParameters(result)