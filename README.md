# Black–Scholes Option Pricing with Crank–Nicolson

A collaborative undergraduate quantitative finance project implementing a finite-difference solver for European call options. The focus is on translating a pricing PDE into a computational algorithm, validating numerical results against an analytical benchmark, and investigating the trade-off between grid resolution and computational cost.

## Methodology

- Transform the Black–Scholes PDE into a forward-in-reversed-time initial-value problem.
- Discretize the stock-price and time dimensions using the Crank–Nicolson scheme, including the payoff and Dirichlet boundary conditions.
- Implement the Thomas algorithm to solve tridiagonal systems in linear time per time step; organize the solver in the `BS_CN` Python class.
- Compare numerical prices with the closed-form Black–Scholes formula across the space-time grid, using 3D surfaces and absolute-error plots.
- Conduct a proportional grid-refinement study and assess empirical convergence at the strike.

## Selected results

The original numerical experiment uses volatility 20%, a continuously compounded risk-free rate of 5%, strike 100, maturity 1 year, and a truncated stock-price domain of 0 to 400. No external market data is needed.

| Metric | Original result |
| --- | ---: |
| Analytical call price at the strike | 10.450584 |
| Numerical call price at the strike (I = N = 200) | 10.440692 |
| Mean absolute error across stock prices at time zero | 0.00096724 |
| Maximum absolute error across stock prices at time zero | 0.01000256 |
| Maximum absolute error across the full space-time grid | 0.1559415 |

### Grid refinement

| Spatial intervals I = time steps N | Numerical price at the strike | Absolute error |
| ---: | ---: | ---: |
| 20 | 9.218319 | 1.232264 |
| 40 | 10.189999 | 0.260585 |
| 80 | 10.388139 | 0.062445 |
| 160 | 10.435111 | 0.015472 |
| 320 | 10.446724 | 0.003860 |
| 640 | 10.449619 | 0.000964 |
| 1280 | 10.450342 | 0.000241 |
| 2560 | 10.450523 | 0.000060 |

![Original grid-refinement experiment](figures/grid_convergence.png)

The error decreases by approximately a factor of four when the finer grids are doubled, consistent with approximately second-order convergence at the at-the-money evaluation point under proportional time and space refinement. The largest space-time error is near the strike and close to maturity, where the payoff is nonsmooth.

All numerical results and the displayed figure are from the original group notebook; they are not newly generated portfolio experiments.

## Limitations and possible improvements

- The payoff kink near the strike can impair local accuracy. Rannacher time-stepping is a potential improvement, not implemented here.
- The finite spatial domain introduces boundary approximation error; sensitivity to the truncation level is worth investigating.
- Python loops and the full space-time solution array increase runtime and memory usage as the grid is refined. Vectorization and compiled banded solvers are potential improvements.
- The reported convergence experiment evaluates a single point for one parameter configuration. It is not a proof of global convergence for all inputs. If the strike does not coincide with a spatial node, interpolation is preferable to rounding the index.

## Repository structure

- `black_scholes_cn.ipynb` — mathematical formulation, original implementation, plots, and numerical experiments.
- `figures/grid_convergence.png` — original convergence plot for quick viewing.
- `requirements.txt` — Python dependencies (unversioned because the original environment was not fully recorded).
- `.gitignore` — local Python and Jupyter files.

## Running the notebook

Use Python 3 and install the dependencies in a local environment:

```bash
python -m pip install -r requirements.txt
jupyter notebook black_scholes_cn.ipynb
```

Run all cells from top to bottom. Fine-grid experiments can take additional time. The notebook retains original outputs; the portfolio adaptation removes assessment-only material and identifying metadata and condenses the mathematical exposition. The core numerical code is unchanged except for comments. The cleaned notebook was structurally validated and all code cells were executed sequentially in Python 3 with a noninteractive Matplotlib backend. The six plots were generated successfully, and the printed numerical results matched the original displayed precision. The stored outputs remain those of the original notebook.

## Project context

Developed as part of an undergraduate quantitative finance course, with my active involvement throughout the project, including mathematical derivation, Python implementation, numerical validation, and error analysis. The project involved collaboration and AI-assisted technical support.
