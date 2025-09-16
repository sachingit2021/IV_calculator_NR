# Option Chain Implied Volatility Smile Using Python

This Python project calculates the implied volatility (IV) smile from an option chain CSV file and fits a quadratic curve to the smile.

## Features
- Data download via NSE option chain website [https://www.nseindia.com/option-chain]
- Uses the Newton-Raphson method to iteratively solve for implied volatility.

## Iteration stops if:

- Difference between Black-Scholes price and market price is sufficiently small (1e-6)

- Vega is too small (prevents division by zero).

Returns None if IV cannot be found

##  Model Fir Evaluation

## R² (Coefficient of Determination): 0.936
- Indicates that 93.6% of the variation in the observed implied volatility is explained by the quadratic model.
- Shows the model is a very good fit for the IV smile.
## MSE (Mean Squared Error): 0.0005
- Measures the average squared difference between observed and predicted IVs.
- A low MSE confirms that the predicted IVs are very close to the market values, implying high accuracy.

## Requirements
Install dependencies:
```bash
pip install -r requirements.txt


