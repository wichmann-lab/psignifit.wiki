Psignifit comes with an automatic pooling utility, which can pool trials of very similar stimulus levels into blocks to reduce the time required for fitting, to profit from the betabinomial model and to improve interpretability of data-plots. 

By default this utility is invoked if you provide more than 35 blocks of data or all your blocks contain only one block and pools all trials with exactly equal stimulus levels. This behaviour is coded in the following option struct fields: 

    options.nblocks        = 35;   % number of blocks required to start pooling
    options.poolMaxGap     = inf;  % maximal number of trials with other stimulus levels between pooled trials
    options.poolMaxLength  = inf;  % maximal number of trials per block
    options.poolxTol       = 0;    % maximal difference in stimulus level from the first trial in a block

Setting these fields will also change the pooling behaviour accordingly.

This way of pooling your data is presumably acceptable for most datasets, but pooling by hand is probably more exact.


Example 1: Always run the pooling routine and pool trials with a maximal difference of .01 in stimulus level by changing these fields:

    options.nblocks   = 0;
    options.poolxTol  = .01;

Example 2: Do not pool trials which are separated by more than one trial of another stimulus level and do not pool more than 20 trials in one block with the following settings:

    options.poolMaxGap = 1;
    options.poolMaxLength = 20;

