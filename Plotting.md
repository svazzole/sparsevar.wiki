## Plotting a generic matrix

To plot a generic matrix, use the function

```r
plotMatrix(M, colors="dark")
```

where `M` is the matrix you want to plot and `colors="dark"` is the color-scale
that is used (`colors` can be `"light"` or `"dark"`).

### Example

Let us generate and plot a random 10x10 matrix
```r
M <- matrix(rnorm(100), ncol=10, nrow=10)
plotMatrix(M)
```
![plot1](images/plot1.png)

To plot the same matrix with a light color scale use
```r
plotMatrix(M, colors="light")
```
![plot2](images/plot2.png)

## Plotting a VAR object

It is possible to plot directly a VAR object (fitted or simulated) using the function

```r
plotVAR(..., colors = "dark")
```

### Example

Now we simulate a VAR(2) process and then we estimate it using `"ENET"` and `"SCAD"`:

```r
sim <- simulateVAR(N = 15, p = 2, sparsity = 0.15, covariance = "block2")
fitENET <- fitVAR(sim$series, p = 2, foldsIDs = TRUE)
fitSCAD <- fitVAR(sim$series, p = 2, penalty = "SCAD", foldsIDs = TRUE)
```

and then we plot all the models
```r
plotVAR(sim, fitENET, fitSCAD, colors = "light")
```
![plot3](images/plot3.png)
