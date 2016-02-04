As we re-parametrized all sigmoids to the common parameter space spanned by threshold and width. To compare those parameters to values from the literature, older fits, etc. we provide a function which transforms our parameters to more common parametrizations. It is called _getStandardParameters_ and requires a parameter vector and the name of a sigmoid for the transformation.

For example this call transforms the threshold and width = 1 sigmoid into the parameters of a cumulative gauss, e.g. mean and standard deviation of the Gaussian:

    getStandardParameters([1,1,.02,.5,0],'gauss')

And this call transforms it to the alpha and beta parameters of a Weibull function:

    getStandardParameters([1,1,.02,.5,0],'Weibull')

To find the parameter value of a fit you may also simply pass the result struct obtained from the fitting procedure:

    getStandardParameters(result)