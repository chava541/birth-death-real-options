# Birth-Death Real Options

When should a firm invest if its customer base follows a birth-death process? This notebook solves the optimal investment trigger, following Pinto, Howell and Paxson, *Modelling the Number of Customers as a Birth and Death Process*.

**Finding:** the birth-death trigger is 5.03, well below the 8.82 given by geometric Brownian motion. It does **not** match the 6.18 quoted for the paper, and that gap is unresolved.

Demand follows

```math
dQ = \mu Q \, dt + \sigma \sqrt{Q} \, dW
```

and the value of waiting solves

```math
\tfrac{1}{2}\sigma^2 Q \, C''(Q) + \mu Q \, C'(Q) - r \, C(Q) = 0.
```

![Sensitivity of the trigger to volatility](figures/trigger_vs_volatility.png)

## Results

Parameters: r = 0.03, mu = 0.01, sigma = 0.30, investment cost = 100.

| Trigger | This notebook | Paper |
|---|---|---|
| Birth-death | 5.0315 | 6.18 |
| Geometric Brownian motion | 8.8197 | 8.82 |
| Marshallian (invest when NPV is zero) | 2.0000 | 2 |

The paper values are the ones quoted in the notebook.

## Method

1. **Frobenius series.** With these parameters the series ends after three terms, so the solution is an exact cubic.
2. **Numerical integration** (RK45) from near zero, as a check. The two solutions differ by less than 1e-7.
3. **Trigger search** using value matching and smooth pasting.
4. **Robustness checks** on the starting point, solver tolerance and a non-terminating case.

![Option value and NPV](figures/option_value.png)

## Notes

- Series and integration give the same trigger, so the mismatch is unlikely to be a numerical error. A different parameter or definition in the paper is one possible cause.
- The notebook mentions a companion Word document, which is not included.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

No external data is needed, and the notebook runs in a few seconds.
