How to fit a VAR(p) model using the function `fitVAR`.

## Usage

```{r}
fitVAR(data, p = 1, penalty = "ENET", method = "cv", ...)
```

The possible parameters are:

* `data`: the matrix containing the time series (row -> observations, cols -> variables);
* `p`: order of the VAR process
* `penalty`: the penalty to use in the least squares. Possible values are: `"ENET"`, `"SCAD"` and `"MCP"`;
* `method`: the method to use to estimate the sparsity parameter(s). Possible values are `"cv"` (cross validation) and `"timeSlice"` (time slicing);
* `...`: other options that can be global or depend on the method or the penalty used.

### Global options
* `scale`: logical. If `TRUE` rescales the data;
* `threshold`: `TRUE` or `FALSE`;

### Method options

#### CV options
* `nfolds`: number of folds in the cross validation (only for `method = "cv"`);
* `nlambda`: the number of lambdas to use in the cross validation (default = 100);
* `type.measure`: `"mae"` or `"mse"` (default). The measure to be used in cross validation;
* `lambda`: the lambda to use after the cross validation. Possible values are `"lambda.min"` or `"lambda.1se"`.  
* `parallel`: logical; to use parallelization during cross validation;
* `ncores`: the number of cores to use when `parallel = TRUE`.

#### Timeslicing options
* `leaveOut`: number of observations to leave out (only for `method = "timeSlice"`);
* `horizon`: the horizon to use for estimating mse/mae (default = 1).

### Penalty options

#### LASSO
* `alpha`: a value in `[0,1]`. `0` is Ridge regression, `1` is LASSO (default);

#### SCAD and MCP
* `picasso`: logical. Determines if you want to use picasso package for SCAD estimation (only when `method = "timeSlice"`);
* `eps`: tolerance.

## Output

An object of the class `var` with type `fit`, containing:

* `mu`: the estimated vector mean of the process;
* `A`: a list containing the `p` estimated matrices of the VAR model;
* `lambda`: the "best" lambda obtained from cross validation or time slicing;
* `mse`: the mean square error;
* `mseSD`: the mean square error standard deviation;
* `time`: elapsed time;
* `series`: the (transformed: centered and/or scaled) time series;
* `residuals`: the time series of the residuals;
* `sigma`: the variance/covariance matrix of the residuals;
* `penalty`: the penalty used;
* `method`: the method used.

## Example

First we simulate a VAR(4) model with `sparsity = 0.1`.
```{r}
set.seed(10101)
sim <- simulateVAR(N = 20, p = 3, sparsity = 0.1)
```
Then we estimate a VAR(4) model using the data we have created before:
```{r}
fit <- fitVAR(sim$series, p = 3, penalty = "ENET", method = "cv")
plotComparisonVAR(sim, fit)
```
![fitVAR3](images/fitVAR3.png)

Let's check the variance/covariance of the residuals:
```{r}
plotMatrix(sim$sigma)
plotMatrix(fit$sigma)
```
![vcovSim](images/vcovSim.png)
![vcovFit](images/vcovFit.png)
