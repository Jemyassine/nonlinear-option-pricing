\# Nonlinear Option Pricing



This repository contains my personal implementation and numerical experiments for nonlinear option pricing methods studied in the M2 Probability \& Finance program.



The project focuses on Monte Carlo methods for early-exercise and path-dependent derivatives, with an emphasis on Bermudan option pricing, regression-based conditional expectations, and primal-dual pricing bounds.



\## Overview



The objective of this project is to implement and compare numerical methods used in nonlinear option pricing, especially for products where closed-form solutions are not available.



The main topics covered are:



\* Bermudan and American-style option pricing

\* Longstaff-Schwartz regression method

\* Tsitsiklis-Van Roy dynamic programming approach

\* Lower-bound pricing through simulated exercise strategies

\* Dual upper-bound pricing using martingale methods

\* Bermudan-Asian option pricing

\* Regression-based estimation of conditional expectations



\## Repository Structure



```text

nonlinear-option-pricing/

│

├── README.md

├── requirements.txt

├── .gitignore

│

├── notebooks/

│   ├── 01\_longstaff\_schwartz.ipynb

│   ├── 02\_dual\_upper\_bound.ipynb

│   └── 03\_bermudan\_asian\_call.ipynb

│

├── results/

│   ├── figures/

│   └── tables/

│

├── docs/

│   └── personal\_notes.md

│

└── report/

&#x20;   └── report.pdf

```



\## Notebooks



\### 1. Longstaff-Schwartz Algorithm



Implementation of the Longstaff-Schwartz Monte Carlo algorithm for Bermudan-style options.



The notebook includes:



\* Black-Scholes path simulation

\* Backward induction

\* Regression of continuation values

\* Exercise strategy construction

\* Independent lower-bound pricing



\### 2. Dual Upper Bound



Implementation of a primal-dual pricing framework for early-exercise options.



The notebook includes:



\* Approximation of the Snell envelope

\* Construction of martingale increments

\* Nested Monte Carlo estimation

\* Dual upper-bound computation

\* Analysis of the duality gap



\### 3. Bermudan-Asian Call



Application of regression-based Monte Carlo pricing to a path-dependent Bermudan-Asian call option.



The notebook includes:



\* Simulation of the underlying and running average

\* Choice of regression basis functions

\* Lower-bound estimation

\* Dual upper-bound estimation

\* Comparison of numerical results



\## Numerical Methods



The project uses Monte Carlo simulation combined with regression techniques to approximate conditional expectations of the form:



```math

\\mathbb{E}\[Y \\mid X\_t]

```



The main pricing logic is based on backward induction:



```math

V\_{t\_i} = \\max \\left( F\_{t\_i}, \\mathbb{E} \\left\[ D\_{t\_i,t\_{i+1}} V\_{t\_{i+1}} \\mid \\mathcal{F}\_{t\_i} \\right] \\right)

```



For lower-bound pricing, the estimated exercise strategy is evaluated on independent Monte Carlo paths.



For upper-bound pricing, a martingale correction is used to construct a dual estimator.



\## Main Results



| Product             |                         Method |      Result |

| ------------------- | -----------------------------: | ----------: |

| Bermudan option     | Longstaff-Schwartz lower bound | to complete |

| Bermudan option     |               Dual upper bound | to complete |

| Bermudan-Asian call |                    Lower bound | to complete |

| Bermudan-Asian call |               Dual upper bound | to complete |



The final table will be updated with numerical results from the notebooks.



\## Technologies



\* Python

\* NumPy

\* Pandas

\* Matplotlib

\* scikit-learn

\* Jupyter Notebook



\## Installation



Clone the repository:



```bash

git clone https://github.com/YOUR\_USERNAME/nonlinear-option-pricing.git

cd nonlinear-option-pricing

```



Create a virtual environment:



```bash

python -m venv venv

```



Activate it on Windows:



```bash

venv\\Scripts\\activate

```



Install the dependencies:



```bash

pip install -r requirements.txt

```



Launch Jupyter:



```bash

jupyter notebook

```



\## Academic Context



This project was developed as a personal implementation and study project in quantitative finance, focused on nonlinear option pricing and Monte Carlo methods for early-exercise derivatives.



The repository contains only my own code, numerical experiments, notes, and results. It does not include copyrighted course slides or proprietary material.



\## Disclaimer



This repository is for educational and research purposes only. It is not intended for production trading, investment advice, or commercial pricing use.



