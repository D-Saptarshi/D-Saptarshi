## Saptarshi Das

I'm a quant analyst at Cloudcraftz AI in Kolkata. Most days I'm building and testing trading strategies for Indian markets, mainly NSE equities and MCX commodities, and the tools that run them live.

I started out in mechanical engineering, then did an MBA in finance at IIM Amritsar. Somewhere along the way I realised I enjoyed the spreadsheets and the Python more than the slide decks, and I've been writing trading code ever since.

**What I'm working on**

- **Order Block**: a live order-book dashboard for NSE and MCX. It watches market depth across the F&O list, ranks the strongest bullish and bearish setups, and emails me when something lines up. FastAPI backend, Plotly front end.
- **A backtesting engine** where the same strategy code runs in backtest, paper and live mode. I've used it to test momentum and mean-reversion ideas on minute data for about 50 instruments.
- **Options research on MCX crude.** A VWAP mean-reversion strategy with a Bollinger squeeze filter has been the most interesting so far. I've also built a volatility-regime straddle and a hedger that rebalances on the Greeks.
- **OptiStream**, an options data pipeline on GCP that computes implied vol and the Greeks every day, so nobody has to do it by hand anymore.

Most of this sits in private repos because it's work code. I'm happy to walk anyone through it.

**What I use**

Python for almost everything (pandas, NumPy, SciPy, scikit-learn), plus some C++ and Mojo when speed matters, and SQL and BigQuery for data. I use Claude a lot when I'm coding.

**Before this** I was a management trainee in finance and analytics at K12 Techno Services, building credit-risk models and Power BI reports.

You can reach me on [LinkedIn](https://linkedin.com/in/saptarshi-das-341495167) or by [email](mailto:saptarshi.das18@gmail.com). My CV is [here](Saptarshi_Das_CV.pdf).
