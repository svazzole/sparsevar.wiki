The function that can be used to create a VAR process of any order is `simulateVAR`.

## Usage

```{r}
simulateVAR(N = 100, p = 1, nobs = 250, rho = 0.5, sparsity = 0.05, mu = 0, method = "normal", covariance = "Toeplitz")
```
where the parameters are
* `N`: the dimension of the VAR model (default `N = 100`);
* `p`: the order of the VAR model (default `p = 1`);
* `nobs`: the number of observation for the series (default `nobs = 250`);
* `rho`: [...];
* `sparsity`: the percentage of non-zero elements in every matrix of the model (default `sparsity = 0.05`);
* `mu`: a N vector for the mean of the process (default `mu = 0`);
* `method`: the distribution used to generate the non-zero entries for the matrices of the VAR. Possible values are `normal, bimodal` (default `method = "normal"`);
* `covariance`: the type of variance/covariance matrix for the process. Possible values are: `block1, block2, Toeplitz, Wishart, diagonal`(default `covariance = "Toeplitz"`).

## Example

In the following we will see how to create a (random) VAR model that can be used for testing pourposes.
First we initialize the random seed to 0:
```{r}
set.seed(0)
```
