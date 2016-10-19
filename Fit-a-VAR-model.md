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
* `...`: other options which are
  * `threshold`: `TRUE` or `FALSE`;
  * `picasso`: `TRUE` or `FALSE`;
  * `leaveOut`: number of observations to leave out (only for `method = "timeSlice"`);
  * `nfolds`: number of folds in the cross validation (only for `method = "cv"`);
  * `lambda`: the lambda to use after the cross validation. Possible values are `"lambda.min"` or `"lambda.1se"`.

## Output

An object of the class `var` with type `fit`, containing:

* `mu`:
* `A`:
* `lambda`:
* `mse`:
* `mseSD`:
* `time`:
* `series`:
* `residuals`:
* `time`:
* `sigma`:
* `penalty`:
* `method`:

## Example

First we simulate a VAR(4) model with `sparsity = 0.1`.
```{r}
set.seed(0)
sim <- simulateVAR(N = 20, p = 4, sparsity = 0.1)
```
Then we estimate a VAR(4) model using the data we have created before:
```{r}
fit <- fitVAR(sim$series, p = 4, penalty = "ENET", method = "cv")
```
