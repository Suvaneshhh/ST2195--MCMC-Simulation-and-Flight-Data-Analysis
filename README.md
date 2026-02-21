# ST2195 Coursework – MCMC Simulation & Flight Data Analysis (R and Python)

## Project Overview

This coursework consists of two major components:

1. Implementation and evaluation of a Markov Chain Monte Carlo (MCMC) algorithm.
2. Large-scale data analysis and predictive modelling using US flight data.

All tasks were implemented in both R and Python with fully reproducible code.

---

# Part 1 – Random Walk Metropolis (MCMC)

## Technical Requirement

The task required implementation of the Random Walk Metropolis (Metropolis–Hastings) algorithm to simulate samples from a specified probability density function.

## What Was Required

- Implement the full MCMC algorithm from scratch.
- Generate a Markov chain of simulated values.
- Estimate distributional properties using Monte Carlo methods.
- Visualise the empirical distribution and compare it to the true density.
- Perform convergence diagnostics using multiple chains.
- Compute and analyse the Rb statistic to assess chain convergence.
- Evaluate how the proposal distribution scale affects convergence behaviour.

## Core Concepts Applied

- Markov chains
- Monte Carlo estimation
- Kernel density estimation
- Convergence diagnostics
- Between-chain and within-chain variance analysis

---

# Part 2 – Flight Delay Data Analysis

## Technical Requirement

Using a large real-world flight dataset, the task required data wrangling, exploratory analysis, and statistical modelling.

## What Was Required

- Select a multi-year subset of the dataset.
- Clean and preprocess raw flight records.
- Engineer relevant features from date, time, airport, and carrier information.
- Identify patterns in flight delays by time and day.
- Analyse whether aircraft age influences delay behaviour.
- Fit yearly logistic regression models to predict flight diversion probability.
- Compare and visualise regression coefficients across years.

## Core Concepts Applied

- Large-scale data handling
- Feature engineering
- Exploratory data analysis
- Logistic regression modelling
- Model interpretation
- Cross-year coefficient comparison
- Data visualisation

---

# Tools Used

- R (RMarkdown)
- Python (Jupyter Notebook)
- Statistical and data analysis libraries
- Visualisation libraries

---

This project demonstrates applied statistical computing, algorithm implementation, model diagnostics, and real-world data analysis using reproducible workflows.