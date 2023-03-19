Module to download price data from the Yahoo Finance API using the [yfinance](https://pypi.org/project/yfinance/) package. Yahoo finance offers a batch download for historical price data if provided with a list of symbols.  

## Price Data





> import yfinance as yf
> symbols = ['TSLA','AAPL','MSFT]
> prices_df = yf.download(symbols, 