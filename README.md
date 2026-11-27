# Deep Hedging with Neural Networks

## Overview

This project implements the deep hedging framework of Buehler et al. (2019) from scratch using PyTorch, exploring neural network-based hedging strategies for European call options under both Black–Scholes and Heston market dynamics.

The objective is to investigate the effectiveness of machine learning in derivatives hedging across complete and incomplete financial markets.

## Methodology

**Black–Scholes Model**
- Monte Carlo simulation of geometric Brownian motion.
- Joint training of 30 time-dependent neural networks.
- Minimisation of terminal hedging error.
- Benchmarking against analytical Black–Scholes delta hedging.

**Heston Model**
- Simulation of stochastic volatility and correlated asset price dynamics.
- Neural network-based hedging using stock price and variance as inputs.
- Optimisation of Average Value at Risk (AVaR).
- Risk-sensitive option pricing at different confidence levels.

## Key Results

- Deep hedging achieves performance comparable to analytical Black–Scholes delta hedging.
- Both Black–Scholes hedging strategies produce P&L distributions centred close to zero.
- Higher AVaR confidence levels result in higher option premiums, reflecting increased risk aversion.

Models were trained on 100,000 simulated paths and evaluated on 10,000 independent test paths.

## Technologies

Python, PyTorch, NumPy, SciPy, Matplotlib, Jupyter Notebook.

## Reference

Buehler, H., Gonon, L., Teichmann, J. and Wood, B. (2019). Deep Hedging. Quantitative Finance, 19(8), 1271–1291.

Developed as part of Machine Learning in Finance & Insurance at ETH Zurich, 2026.
