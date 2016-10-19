How to fit a VAR(p) model using the function `fitVAR`.

## Usage

```{r}
fitVAR(data, p = 1, penalty = "ENET", method = "cv", ...)
```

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
