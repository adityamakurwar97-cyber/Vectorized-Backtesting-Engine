# Vectorized-Backtesting-Engine
Goal: Build your own backtester instead of using a library. Method: Signal → position → PnL pipeline. Add transaction costs, slippage and STT. Shift signals by 1 bar to avoid look-ahead. Metrics: CAGR, Sharpe, Sortino, max drawdown, turnover. Output: A reusable Backtester class with unit tests. Stack: NumPy, pandas, pytest.
