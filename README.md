# apw_lab3
monte carlo + bootstrapping

To estimate volatility one can use the method with historical (rolling) volatility, which measures the annualized sample standard deviation of log returns, r_t = \ln(S_t / S_t-1}), over a rolling window of n trading days.

While straightforward to compute, this method reacts slowly to sudden market crashes. 
