# Time Varying Mediation Function: Binary Outcome and Two Treatment Arms (Exposure Groups)
- Yajnaseni Chakraborti yajnaseni.chakraborti@temple.edu
- Harry Zobel harryzobeljr@gmail.com 
- Xizhen Cai cai.xizhen@gmail.com
- Donna L. Coffman donna.coffman@temple.edu

## Introduction

The purpose of this vignette is to provide users with a step-by-step guide for performing and interpreting the results of a time varying mediation analysis with 2 treatment (exposure) groups and a binary outcome. Please note, that this package has been built considering the structure of a panel data, where each subject/participant has repeated responses (collected over time) for the variables of interest (outcome and mediator). However, we are not addressing the dynamic treatment regimens problem in this package. Therefore, we have assumed the scenario where the treatment (exposure) is constant and does not change over time.

### Data

We will rely on a dataset, simulated based on the **_Wisconsin Smokers' Health Study 2_ dataset (Baker et al., 2016)**, which includes 1086 individuals across 3 treatment conditions. One-third of participants received only a `nicotine patch`; another one-third received `varenicline` and the final third of participants received a `combination nicotine replacement therapy (NRT)` which is nicotine patch + nicotine mini-lozenge. For our illustration, the outcome of interest is `daily smoking status` a binary variable derived from variables recording the number of cigarettes smoked by the participants. In addition, mediator variables were collected by asking participants if they felt a `negative mood in the last fifteen minutes`, whether they `wanted to smoke in the last 15 minutes`, or `cessation fatigue` recording how tired a participant felt of trying to quit smoking (7-point Likert scale). Both the outcome and mediator variables were assessed 2x per day over the course of twenty-eight days. The assessments were recorded daily (2x per day) for the first two weeks (rendering 30 time points of response since assessments start on day 0 post target quit day), and every other day (2x per day) for weeks 3 and 4 (rendering 14 time points of response).

A traditional approach to analyzing this type of data would be to utilize a mediation analysis. First, a single direct effect would be calculated by regressing the outcome on the treatment condition. Next, a single indirect effect would be computed by multiplying the effect of treatment condition on the mediator by the effect of the mediator on the outcome. However, this method potentially misses important information about the dynamic effect that a mediator may have over time. Specifically, we hypothesize that mood changes and thus, its mediating effect on one’s feelings of quitting smoking is likely to vary over time. We, therefore, propose a time varying mediation analysis which estimates the mediation effect as a function that varies over time.

The `tvmb` function like `tvma` is developed for analyzing the mediation effect of 2 treatment (exposure) groups.

## Getting started

To use the time varying mediation analysis package in R, you must first install the package and load it. Before that, make sure you have `R version 4.0.3`. There are two ways to install the package from the CRAN (Comprehensive R Archive Network) repository, by using `install.packages` or `devtools` function. 

```{r, eval = FALSE}
install.packages("tvmediation", dependencies = TRUE)
library(tvmediation)
```

The equivalent code using `devtools` is:
```{r, eval = FALSE}
devtools::install_cran("tvmediation", dependencies = TRUE) # MAKE SURE YOU HAVE devtools INSTALLED AND LOADED #
library(tvmediation)
```

If you do not have `devtools` installed and loaded, you can do so using the following set of codes:
```{r, eval = FALSE}
install.packages("devtools", dependencies = TRUE)
library(devtools)
```

Alternatively, if you want to install the package directly from the github repository to access new or revised functions in development, the following code is required:
```{r, eval = FALSE}
devtools::install_github("dcoffman/tvmediation", dependencies = TRUE) # MAKE SURE YOU HAVE devtools INSTALLED AND LOADED #
library(tvmediation)
```

## Formatting your data before calling the `tvmb` function

Once installed, you can type `?tvmediation` in the console to view the package documentation, as well as links to the important functions and data included in the package. The time-varying mediation analysis for the binary outcome and 2 exposure groups, relies on 2 user functions `tvmb` and `LongToWide` as well as a number of internal functions of the `tvmediation` package.

The `tvmb` function requires 4 necessary and 5 optional input variables.

1. `treatment` A binary vector with treatment schedule
2. `t.seq` The time sequence of the measures
3. `mediator` The matrix of mediator values in wide format
4. `outcome` The matrix of outcome values in wide format

The optional inputs are:

5. `span` Numeric value of the span to be used for LOESS regression. Default = 0.75.
6. `plot` TRUE or FALSE for plotting mediation effect. The default value is "FALSE".
7. `CI` "none" or "boot" method of deriving confidence intervals. The default value is "boot".
8. `replicates` Number of replicates for bootstrapping confidence intervals. The default value is 500.
9. `verbose` TRUE or FALSE for printing results to screen. The default value is "FALSE".

Note that, unlike `tvma` and `tvma_3trt` functions, the time points at which mediation effects are estimated, cannot be different than the recorded response time points `t.seq`. Thus while `tvma` and `tvma_3trt` have the provision of different `t.est` than `t.seq`, `tvmb` does not have that provision.

The dataset we will use for our illustration is named `smoker` and is also included in the package.

To load the simulated dataset `smoker.rda`, type:
```{r}
data(smoker)
```

The `smoker` data frame is organized in a Long format with `SubjectID` repeating over multiple rows for each participant. The `tvmb` function requires that our data be in a Wide format in order to accurately estimate the time varying mediator coefficients. The `tvmediation` package includes a useful function `LongToWide` to help users properly format their data for analysis.

`LongToWide` has 3 main input arguments, and a fourth optional argument.

1. `subject.id` requires a column of subject identifiers. 
2. `time.sequences` requires a column of time points.
3. `outcome` requires a column of measures that are to be transposed.
4. `verbose` is an option that can be turned on to print the output of `LongToWide` to the console

The output of `LongToWide` is a matrix of data in a wide format where columns represent the subjects and rows represent the time sequence. Thus each cell contains the j-th subject's response at the i-th time point.

As the `tvmb` function will require two matrices, one for mediators, and one for outcomes, we will use the `LongToWide` function twice as seen below:

```{r}
mediator <- LongToWide(smoker$SubjectID, smoker$timeseq, smoker$NegMoodLst15min)
outcome <- LongToWide(smoker$SubjectID, smoker$timeseq, smoker$smoke_status)
```
Now your dataset might not always be in a long format which requires to be converted in a wide format using the `LongToWide` function. Your data might already be in wide format, in which case there is no need to use the `LongToWide` function and you can simply subset your dataset/dataframe. However, please note that `mediator` and `outcome` must be of class `matrix`; hence make sure you convert the class-type of the subsetted datasets to `matrix` before proceeding. This can be done using the R function `as.matrix`.

The function still requires 2 more variables that we have not yet created:

1. `treatment` A binary numeric vector with treatment schedule
2. `t.seq` A numeric vector of the time sequence of the measures

If there are two treatment groups, create a `treatment` variable with the following assignment: `1` for the comparator group and `0` for the placebo group. If there are three treatment groups, two dummy variables clearly indicating `treatment1`, `treatment2` and `placebo` need to be created. An example is given as follows. In the `smoker.rda` dataset, three columns indicating the assignment of the three treatments are present.

Creating two dummy variables to indicate whether a participant was given `varenicline` or `combination NRT`. `NRT1` indicates whether a subject received `varenicline` or not. `NRT2` indicates whether a subject received `combination NRT` or not. Each subject's response for the treatment group (e.g. `varenicline`) was converted to a numeric value, and 1 was subtracted to yield a vector of zeros and ones.

```{r}
# Step 1: Since each subject has multiple rows of data, extract the unique response of each subject to receiving `varenicline`. The data is still in dataframe format.
trtv <- unique(smoker[ , c("SubjectID","varenicline")])

# Step 2: `2` to those subjects who received `varenicline` and `1` to the rest. The data is now in vector format.
trtv2 <- as.numeric(trtv[ , 2])

# Step 3: subtract 1 from these numeric responses and procure a vector of zeros and ones
NRT1 <- trtv2 -1
```

```{r}
# Step 1: Since each subject has multiple rows of data, extract the unique response of each subject to receiving `combination NRT`. The data is still in dataframe format.
trtc <- unique(smoker[ , c("SubjectID","comboNRT")])

# Step 2: `2` to those subjects who received `combination NRT` and `1` to the rest. The data is now in vector format.
trtc2 <- as.numeric(trtc[ , 2])

# Step 3: subtract 1 from these numeric responses and procure a vector of zeros and ones
NRT2 <- trtc2 -1
```

This steps can be alternatively collated into a single step and written as follows:
```{r}
NRT1 <- as.numeric(unique(smoker[ ,c("SubjectID","varenicline")])[,2])-1
NRT2 <- as.numeric(unique(smoker[ ,c("SubjectID","comboNRT")])[,2])-1
```

Depending on our exposure of interest, i.e. whether we want to compare the mediation effects observed among participants with `varenicline` vs. `placebo (nicotine patch)`, or `combination NRT` vs. `placebo`, or `varenicline` vs. `combination NRT`, a final variable was derived based on these two variables.

For example, the following codes are to derive the final variable to compare the mediation effects observed among participants with `varenicline` vs. `placebo (nicotine patch)`.

```{r}
treatment= rep(NA,1086) # replace 1086 with the number of subjects in your study #
treatment = ifelse(NRT1==1 & NRT2==0, 1, ifelse(NRT1==0 & NRT2==0,0,NA))
```

The current version of the `tvmb` function only supports two treatment options. Therefore, in order to estimate the mediation effects observed among participants with `combination NRT` vs. `placebo`, the above code would be changed to,

```{r}
treatment= rep(NA,1086)
treatment = ifelse(NRT1==0 & NRT2==1, 1, ifelse(NRT1==0 & NRT2==0,0,NA))
```

In case the user is interested in the mediation effects observed among participants with `varenicline` vs. `not varenicline` or `combination NRT` vs. `not combination NRT1` where the comparator group is a collective of the remaining 2 treatment groups, kindly refer to the `tvma` function vignette for guidance.

To generate `t.seq` we found only one instance of each time point and then sorted from smallest to largest. There are 44 unique time points in our dataset where `0` after decimal indicates measurement recorded in the morning and `5` after decimal indicates measurement recorded in the evening.
```{r}
t.seq <- sort(unique(smoker$timeseq))
```

We are now ready to perform our time varying mediation analysis.

## Calling the `tvmb` function

As discussed earlier, the `tvmb` function requires 4 necessary and 5 optional input variables.

1. `treatment` A binary vector with treatment schedule
2. `t.seq` The time sequence of the measures
3. `mediator` The matrix of mediator values in wide format
4. `outcome` The matrix of outcome values in wide format

The optional inputs are:

5. `span` Numeric value of the span to be used for LOESS regression. Default = 0.75.
6. `plot` TRUE or FALSE for plotting mediation effect. The default value is "FALSE".
7. `CI` "none" or "boot" method of deriving confidence intervals. The default value is "boot".
8. `replicates` Number of replicates for bootstrapping confidence intervals. The default value is 500.
9. `verbose` TRUE or FALSE for printing results to screen. The default value is "FALSE".

We will call our function with additional optional argument `plot=TRUE`. The rest of the optional arguments are left to their respective default values.

```{r, fig.width = 18, fig.height = 10, results='hide', fig.keep='all'} 
results_tvmb <- tvmb(treatment, t.seq, mediator, outcome, plot = TRUE)
```

## Results

The `tvmb` function returns a list of results including:

1.  `alpha_hat` the estimated main treatment arm (exposure group) of interest effect on mediator 
2.  `CI.lower.a` the lower limit of confidence intervals for coefficient alpha_hat
3.  `CI.upper.a` the upper limit of confidence intervals for coefficient alpha_hat
4.  `gamma_hat` the estimated main treatment arm (exposure group) of interest effect on outcome
5.  `CI.lower.g` the lower limit of confidence intervals for coefficient gamma_hat
6.  `CI.upper.g` the upper limit of confidence intervals for coefficient gamma_hat
7.  `beta_hat` the estimated effect of the mediator on the outcome
8.  `CI.lower.b` the lower limit of confidence intervals for coefficient beta_hat
9.  `CI.upper.b` the upper limit of confidence intervals for coefficient beta_hat
10. `tau_hat`    the estimated main treatment arm (exposure group) of interest effect on outcome, excluding adjustment for mediator
11. `CI.lower.t` the lower limit of confidence intervals for coefficient tau_hat
12. `CI.upper.t` the upper limit of confidence intervals for coefficient tau_hat
13. `medEffect` the time varying mediation effect - main treatment arm (exposure group) of interest on outcome (estimated via product method)

Optional returns based on arguments `CI = "boot"` passed by the user include:

14. `CI.low` the lower limit of confidence intervals of the time varying mediation effect `medEffect`
15. `CI.upper` the upper limit of confidence intervals of the time varying mediation effect `medEffect`

The above estimates are compiled in a single dataframe which can be accessed using `results_tvmb$Estimates`. 

At each time point of interest `timeseq = t.seq`, the effects of the treatment (exposure) on the mediator, exposure on the outcome (adjusted and not adjusted for the mediator), and mediator on the outcome are estimated along with the respective 95% confidence intervals (CIs). The CIs are computed via a non-parametric bootstrap method **(Efron and Tibshirani, 1986)**, drawing samples of size 1086 from the original sample with replacement, estimating the sample mean and then applying the percentile method to compute the 95% CIs. Note that the confidence intervals for the `alpha`, `gamma`, `beta` and `tau` coefficients `(alpha_hat, gamma_hat, beta_hat, tau_hat)` are computed regardless of the value of `CI` argument in the function. In the above results, `medEffect` is the estimated mediation effect of `varenicline` compared to `nicotine patch only`, that varies over `timeseq`. For `CI = "boot"` (which is the default option unless the user chooses otherwise) the 95% CI (`CI.low`, `CI.upper`) of `medEffect` is estimated via similar bootstrapping and percentile technique described earlier for the coefficients. 

If `plot = TRUE` argument is passed, the results will also include the following figures:

16. `plot1_a` plot for `alpha_hat` with 95% CIs across timeseq (`= t.seq`)
17. `plot2_g` plot for `gamma_hat` with 95% CIs across timeseq (`= t.seq`)
18. `plot3_b` plot for `beta_hat` with 95% CIs across timeseq (`= t.seq`)
19. `plot4_t` plot for `tau_hat` with 95% CIs across timeseq (`= t.seq`)
20. `MedEff` plot for `medEffect` across timeseq (`= t.seq`)
21. `MedEff_CI` plot for `medEffect` with 95% CIs across timeseq (`= t.seq`)
22. `bootstrap` plot for estimated `medEffect`(s) from bootstrapped samples across timeseq (`= t.seq`)

We recommend using the plots to interpret your findings as it may be difficult to derive meaning from the numerical values alone. To display the plots, use `results_tvmb$` followed by the name of the plot to access the required plot accordingly. For example: `results_tvmb$plot1_a` will display the plot for `alpha_hat` with 95% CIs across time sequence.

The `tvmb` function computes bootstrap confidence intervals by default. Therefore, the user may decide not to bootstrap CIs for the mediation effect by specifying `CI = "none"`. However if by mistake the user specifies `CI = "none"` and `replicates = 500` simultaneously, the function will not display an error, but simply execute without computing the CIs for mediation effect. Note that the CIs for the individual effects of exposure on mediator and mediator on the outcome is computed even if the user passes the argument `CI = "none"`.


## Summary

The `tvmediation` package provides a robust set of functions for estimating mediation effects that vary over time. The development of this tool has widespread application for use in human behavior research, clinical trials, addiction research, and others. By adopting the Time Varying Mediation Analysis for your data, we hope to characterize the realistic nature of an effect over time as opposed to the traditional approach of estimating an effect based on its single occurrence.

## References

1. Baker TB, Piper ME, Stein JH, et al. Effects of Nicotine Patch vs Varenicline vs Combination Nicotine Replacement Therapy on Smoking Cessation at 26 Weeks: A Randomized Clinical Trial. JAMA. 2016;315(4):371. [doi:10.1001/jama.2015.19284](https://jamanetwork.com/journals/jama/fullarticle/2484340)

2. B. Efron, R. Tibshirani. Bootstrap Methods for Standard Errors, Confidence Intervals, and Other Measures of Statistical Accuracy. Statistical Science. 1986;1(1):54-75. [doi:10.1214/ss/1177013815](https://projecteuclid.org/euclid.ss/1177013815)