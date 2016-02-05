Psignifit comes with an automatic pooling utility, which can pool trials of very similar stimulus levels into blocks to reduce the time required for fitting, to profit from the beta-binomial model and to improve interpretability of data-plots. 

By default this utility is invoked if you provide more than 25 blocks of data or all your blocks contain only one trial. Psignifit pools all trials with exactly equal stimulus levels. This behaviour is coded in the following _option_ struct fields: 

    options.nblocks        = 25;   % number of blocks required to start pooling
    options.poolMaxGap     = inf;  % maximal number of trials with other stimulus levels between pooled trials
    options.poolMaxLength  = inf;  % maximal number of trials per block
    options.poolxTol       = 0;    % maximal difference in stimulus level from the first trial in a block

Setting these fields will change the pooling behaviour accordingly.

This way of pooling data is presumably acceptable for many datasets, but pooling by hand is probably more exact.

***

For illustration we will use a dataset obtained from running a Quest run with 400 trials, which comes with the toolbox in _demo_008_

First we fit this dataset using the settings for a 2AFC experiment and a normal distribution. See [Priors](https://github.com/wichmann-lab/psignifit/wiki/Priors) for arguments why we pass a stimulusRange here.

    options = struct;
    options.expType = '2AFC';
    options.sigmoidName = 'norm';
    options.stimulusRange = [.25,1.75];
    res = psignifit(data,options);

Note that this takes a bit longer than usual.
Let's have a look at what psignifit did automatically here:

    plotPsych(res)

[[images/demo_008_1.png]]

Each block contains only very few trials  Thus the beta-binomial model  cannot help much to correct for overdispersion. Furthermore the many lines of data slow psignifit down.

By default psignifit pooled only trials collected  at the exact same stimulus level, but all of them.

We can allow psignifit to pool trials which differ by um to 0.01 to reach more pooling and plot the result: 

    options.poolxTol = 0.01;
    resPool1 = psignifit(data,options);
    plotPsych(resPool1)

[[images/demo_008_2.png]]

Now we pooled quite strongly

The other two options allow us to restrict which trials should be pooled again. For example we could restrict the number of trials to 25 per block:

    options.poolMaxLength = 25;
    resPool2 = psignifit(data,options);
    plotPsych(resPool2)


[[images/demo_008_3.png]]

This brakes the large blocks up again allowing us to notice if there was more variability over time than expected.

The last option gives us a different rule to achieve something in a similar direction: We can enforce that a block must be collected en bloc like this:

    options.poolMaxLength = inf;
    options.poolMaxGap = 0;
    resPool3 = psignifit(data,options);
    plotPsych(resPool3)

[[images/demo_008_4.png]]

Values between 0 and infinity will allow "gaps" of maximally _options.poolMaxGap_ trials which are not included into the block (because their stimulus level differs to much).

Of course all pooling options can be combined.
