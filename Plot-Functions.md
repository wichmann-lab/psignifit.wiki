Here we explain the basic plot functions of psignifit 4. Most of the functions return the handle of the axis they plotted in to enable you to plot further details and change axis properties after the plot. 

Most functions require you to pass the result struct obtained from the _psignifit_ function and an additional _plotOptions_ struct, which allows you to pass options to format the plot. To initialize an empty struct use the following command as for the _options_ struct for the initial fitting:

    plotOptions = struct;

Different plotting functions use different fields of this struct as discribed below.

## plotPsych 
This function plots the fitted psychometric function with the measured data. It takes the _result_ struct you want to plot and an optional _plotOptions_ struct with plotting options as input.

    plotPsych(result,plotOptions)

[[images/demo_005_1.png]]

The following fields of the _plotOptions_ struct may be provided (the value gives the standard value):

    plotOptions.h              = gca;                  % axes handle to plot in
    plotOptions.dataColor      = [0,105/255,170/255];  % colour of the data points
    plotOptions.plotData       = 1;                    % Shall the data be plotted at all?
    plotOptions.lineColor      = [0,0,0];              % Colour of the psychometric function
    plotOptions.lineWidth      = 2;                    % Thickness of the psychometric function
    plotOptions.xLabel         = 'Stimulus Level';     % X-Axis label
    plotOptions.yLabel         = 'Percent Correct';    % Y-Axis label
    plotOptions.labelSize      = 15;                   % Font size for labels
    plotOptions.fontSize       = 10;                   % Tick Font size
    plotOptions.fontName       = 'Helvetica';          % Font type
    plotOptions.tufteAxis      = false;                % use custom drawn axis 
    plotOptions.plotPar        = true;                 % plot indications of threshold and asymptotes
    plotOptions.aspectRatio    = false;                % sets the aspect ratio to a golden ratio
    plotOptions.extrapolLength = .2;                   % how far to extrapolate from the data
                                                       % (in proportion of the data range) 
    plotOptions.CIthresh       = false;                % plot a confidence interval at threshold

## plotMarginal
This function plots the marginal posterior density for a single parameter. As input it requires a results struct, the parameter to plot _dim_ and an options struct. (As usual possible values for _dim_ are: _1 = threshold, 2 = width, 3 = lambda, 4 = gamma, 5 = sigma_)

    plotMarginal(result,dim,plotOptions)

[[images/demo_005_2.png]]

The grey shadow corresponds to the chosen confidence interval and the black line shows the point estimate for the plotted parameter. The prior is also included in the plot as a grey dashed line. The difference between the posterior and the prior provides visual information about how much you have learned about the parameters of the psychometric function from the data. If all posteriors are very similar to the priors, you may either have insufficient data and/or have specified too narrow (specific) priors.

In the _plotOptions_ struct you may set the following options with their respective default values assigned to change the behaviour of the plot:

    plotOptions.h              = gca;                 % axes handle to plot in
    plotOptions.lineColor      = [0,105/255,170/255]; % colour of the density
    plotOptions.lineWidth      = 2;                   % width of the plotline
    plotOptions.xLabel         = [parameter name];    % X-Axis label
    plotOptions.yLabel         = 'Marginal Density';  % Y-Axis label
    plotOptions.labelSize      = 15;                  % Font size for the label
    plotOptions.tufteAxis      = false;               % custom axis drawing enabled
    plotOptions.prior          = true;                % include the prior as a dashed weak line
    plotOptions.priorColor     = [.7,.7,.7];          % colour of the prior distribution
    plotOptions.CIpatch        = true;                % draw the patch for the confidence interval
    plotOptions.plotPE         = true;                % plot the point estimate?


## plot2D
This plots 2 dimensional posterior marginals. As input this function expects the result struct, two numbers for the two parameters to plot against each other (y=_par1_, x=_par2) and optionally an options struct for further options.

    plot2D(result,par1,par2,plotOptions)

[[images/demo_005_3.png]]

As options the following fields in _plotOptions_ can be set: 

    plotOptions.h         = gca;               % axes handle to plot in
    plotOptions.colorMap  = getColormap;       % A colourmap for the posterior
    plotOptions.labelSize = 15;                % FontSize for the labels
    plotOptions.fontSize  = 10;                % FontSize for the ticks
    plotOptions.label1    = [parameter name]   % label for the first parameter
    plotOptopms.label2    = [parameter name]   % label for the second parameter

## plotBayes
This function is a tool to look at the posterior density of the parameter. It plots a grid of all 2 parameter combinations of marginals. By clicking on them you can enlarge and shrink them again. If a parameter is fixed in the analysis you will see a 1 dimensional plot in the overview and the enlarging will give you the one dimensional marginal plot.

    plotBayes(result)

[[images/demo_005_4.png]]



## plotPrior
As a tool this function plots the used priors of the provided result struct.

    plotPrior(result)

[[images/demo_005_5.png]]

## Plotting multiple functions 
To plot multiple functions and access the individual ones to produce legends or change individual ones the functions plotPsych and plotMarginal return handles to the line objects they plot. For example a legend with individual entries for two functions can be created like this:

    plotOptions.lineColor = [1,0,0]
    [hline,hdata] = plotPsych(res);
    hold on
    [hline2,hdata2] = plotPsych(res2,plotOptions);
    legend([hline,hline2],'Fit1','Fit2')

[[images/MultipleFun.png]]

Also this allows you to change the attributes of the plotted line after plotting. The same goes for plotting multiple marginals in one plot using plotMarginal.