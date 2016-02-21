
Depending on the experimental condition, the experimenter has different a priori knowledge about the asymptotes. In psignifit 4 this is handled by an option called _expType_ ("experiment type"). There are three different types available: 

### nAFC Experiments ###
The first is meant for n-alternative-forced-choice experiments, i. e. for experiments for which n alternatives are given, an answer is enforced and exactly one alternative is right. You can choose it with the following options:

    options.expType        = 'nAFC';
    options.expN           = n;

If you use 2, 3 or 4 alternatives you may also just pass one of these, which are internally converted.

    options.expType        = '2AFC';
    options.expType        = '3AFC';
    options.expType        = '4AFC';

This mode fixes the lower asymptote gamma to 1/n and leaves the upper asymptote free to vary.

### Yes/No Experiments ###
Intended for simple detection experiments asking subjects whether they perceived a single presented stimulus or not, or any other experiment which has two possible answers of which one is reached for "high" stimulus levels and the other for "low" stimulus levels. You choose it with:

    options.expType        = 'YesNo';

This sets both asymptotes free to vary and applies a prior to them favouring small values, e.g. asymptotes near 0 and 1 respectively.

### Equal Asymptote Experiments ###
This setting is essentially a special case of Yes/No experiments. Here the asymptotes are "yoked", i. e. they are assumed to be equally far from 0 or 1. This corresponds to the assumption that stimulus independent errors are equally likely for clear "Yes" answers as for clear "No" answers. It is chosen with:

    options.expType        = 'equalAsymptote';

Note that this will make fitting the psychometric function considerably faster than "YesNo" because psignifit 4 has to only fit four rather than five parameters.