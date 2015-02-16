If you want to fix parameters in your fit you can do so by setting the fixedPars of the options struct. This is a vector with 5 entries for the five parameters in usual order (threshold, widht, lapse, guess and sigma(overdispersion)). Enter a NaN for unfixed parameters and a number for parameters you want to fix. 

For example 

    options.fixedPars = NaN(5,1);
    options.fixedPars(3) = .01;

fixes the lapse rate at 1% 

And the following fixes all parameters except the threshold and the width

    options.fixedPars = [NaN;NaN;.01,.5,0];

which is not recommended, but should work