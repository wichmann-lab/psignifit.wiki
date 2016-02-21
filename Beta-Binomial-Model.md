Psignifit 4 allows to fit a beta-binomial model to data instead of the standard binomial model. The beta-binomial model allows to model overdispersion, i.e. to cover cases in which the numbers of correct trials are more variable than they should be according to the standard binomial observer model.

We employ the beta-binomial model in psignifit 4 and thus want to give a short introduction to this model here. For more details refer to our paper referenced [here](https://github.com/wichmann-lab/psignifit/wiki). There we also show a broad range of simulations showing that using the beta-binomial model helps to cover overdispersion indeed.

### Definition
According to the binomial model---the usual model for psychometric functions---each trial has a success probability given directly by the psychometric function evaluated at the given stimulus level. It is then drawn to be correct or incorrect independent of all other trials.

In contrast, the _beta-binomial model_ assumes that the success probability itself is randomly drawn for each block from a [beta distribution](https://en.wikipedia.org/wiki/Beta_distribution) around the psychometric function value. Then the trials are drawn with their respective success probability. 

To use the beta-binomial model, we re-parametrized the beta distribution such that:

    Expected Value = psychometric function value p
    Variance = eta * p (1-p)

, i.e. the mean of the beta-distribution is the value of the psychometric function and the variance is scaled by an additional parameter _eta_. _Eta_ is always between 0, for which the model equals the binomial model, and 1, indicating maximal overdispersion.

The beta-binomial induces two changes:

1. The variance of the blocks around the psychometric function is increased, depending on the variance of the beta-distribution. We set the variance of the beta-distribution to eta times the maximum possible value, using eta,the 5th, new parameter of our psychometric function.
2. The trials within one block are no longer independent but positively associated. 

### Practice & Interpretation
In practice the effect of the beta-binomial model can be seen in two places:

1. The psychometric function now has a 5th parameter, _eta_. _Eta_ measures how strongly the data is overdispersed. 
2. The credible intervals for all other parameters are slightly wider than with the binomial model and become wider if the data show higher variance.

How strongly these effects are visible in the results depends mainly on our prior on _eta_, i.e. how strongly we believe the data could be overdispersed. For standard purposes we chose a compromise prior, which yields reasonable coverage of the credible intervals for overdispersed data, but is not too conservative if there is no overdispersion. 

For details on this prior refer to S.5. in the supplementary material of our article. Especially if you plan to change this prior. Information on how to change it can be found on the [Priors page](https://github.com/wichmann-lab/psignifit/wiki/Priors).

### Blocking
As the beta-binomial model increases the variance by coupling the trials in one _block_, it becomes important which trials are blocked together. Thus we want to mention some observations and recommendations on blocking here, which are discussed more thoroughly in the paper:

1. If the data naturally comes as blocks, e.g. of different experimental sessions, these should be the blocks in the analysis.
2. If all blocks contain only one trial each, the beta-binomial model becomes the binomial model and the advantage of the beta-binomial model is lost.
3. Pooling too many trials into one block degrades inference less than blocking too few.

Thus our recommendation is to block all trials at a given stimulus level, unless they were collected separately or under different conditions.

If you want to automatically pool trials, have a look at the automatic [pooling utility](https://github.com/wichmann-lab/psignifit/wiki/Pooling-Utility) of psignifit.