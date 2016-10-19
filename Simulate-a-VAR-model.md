In the following we will see how to create a (random) VAR model that can be used for testing pourposes.

***

The function that can be used to create a VAR process of any order is `simulateVAR`.
Usage
```{r}
simulateVAR(N, p, nobs, rho, sparsity, mu, method, covariance)
```
where the parameters are
* `N`:
* `p`:
* `nobs`:
* `rho`:
* `sparsity`:
* `mu`:
* `method`:
* `covariance`:

First we initialize the random seed to 0:
```{r}
set.seed(0)
```
