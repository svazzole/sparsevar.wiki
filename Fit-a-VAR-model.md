How to fit a VAR(p) model using the function `fitVAR`.

## Usage

## Example

```{r}
set.seed(0)
sim <- simulateVAR(N = 20, p = 4, sparsity = 0.1)
fit <- fitVAR(sim$series, p = 4, penalty = "ENET", method = "cv")
```