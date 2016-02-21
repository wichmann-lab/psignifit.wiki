Psignifit 4 allows to fit a beta-binomial model to data instead of the standard binomial model. The beta-binomial model allows to model overdispersion, i.e. to cover cases in which the numbers of correct trials are more variable than they should be according to the standard binomial observer model.

Here we provide a very short introduction to the beta-binomial model. For more details refer to our [paper](https://github.com/wichmann-lab/psignifit/wiki). In our paper we show a broad range of simulations suggesting that using the beta-binomial model indeed helps to cover overdispersion.

### Definition
According to the binomial model---the usual model for psychometric functions---each trial has a success probability given directly by the psychometric function evaluated at the given stimulus level. It is then drawn to be correct or incorrect independent of all other trials.

In contrast, the _beta-binomial model_ assumes that the success probability itself is randomly drawn for each block from a [beta distribution](https://en.wikipedia.org/wiki/Beta_distribution) around the psychometric function value. Then the trials are drawn with their respective success probability. 

To use the beta-binomial model, we re-parametrized the beta distribution such that:

    Expected Value = psychometric function value p
    Variance = eta * p (1-p),

i.e. the mean of the beta-distribution is the value of the psychometric function and the variance is scaled by an additional parameter _eta_. _Eta_ is always between 0, for which the model equals the binomial model, and 1, indicating maximal overdispersion.

The beta-binomial induces two changes:

1. The variance of the blocks around the psychometric function is increased, depending on the variance of the beta-distribution. We set the variance of the beta-distribution to eta times the maximum possible value. In our software eta is the 5th parameter of our psychometric function---this 5th parameter is not part of any other psychometric function software as far as we are aware (as of 21.02.2016).
2. The trials within one block are no longer independent but positively associated. 

### Practical consequences & Interpretation
In practice the effect of the beta-binomial model can be seen in two places:

1. The psychometric function now has a 5th parameter, _eta_. _Eta_ measures how strongly the data is overdispersed. 
2. The credible intervals for all other parameters are slightly wider than with the binomial model and become wider if the data show higher variance.

How strongly these effects are depends on the data and on our prior on _eta_, i.e. how strongly we believe the data could be overdispersed. For standard purposes we chose a compromise prior, which yields reasonable coverage of the credible intervals for overdispersed data, but is not too conservative if there is no overdispersion. For details on this prior refer to S.5. in the supplementary material of our [paper](https://github.com/wichmann-lab/psignifit/wiki). Information on how to change it can be found on the [Priors page](https://github.com/wichmann-lab/psignifit/wiki/Priors).

### Blocking
As the beta-binomial model increases the variance by coupling the trials in one _block_, it becomes important which trials are blocked together. Thus we mention some observations and recommendations on blocking, which are discussed more thoroughly in the paper:

1. If the data naturally comes as blocks, e.g. of different experimental sessions, these should be the blocks in the analysis.
2. If all "blocks" contain only one trial each, the beta-binomial model becomes the binomial model and the advantage of the beta-binomial model is lost.
3. Pooling too many trials into one block degrades inference less than blocking too few.

If you want to automatically pool trials, have a look at the automatic [pooling utility](https://github.com/wichmann-lab/psignifit/wiki/Pooling-Utility) of psignifit.