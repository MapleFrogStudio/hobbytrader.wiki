>**TODO: Move this information to scrappers page** 

Module to grab lists of predefined symbols from different sources (Wikipedia or github datasets)  
The pandas [.read_html](https://pandas.pydata.org/docs/reference/api/pandas.read_html.html) or [.read_csv](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html) functions are used to capture the target date and store it as a columnar DataFrame..  
The data grabbed can then be used to build a list of stock symbols to download historical price data later on.

## Wikipedia  
The wikipedia page for the  List of [S&P 500 companies](https://en.wikipedia.org/wiki/List_of_S%26P_500_companies#S&P_500_component_stocks) contains the following table
![Wikipedia Table](images/sp500table.png "S&P 500 Companies")    
  
| Function   | Description   |
|:----      |:---           |
| grab_SP500_from_wikipedia() | Grabs stock symbols list for S&P500 from Wikipedia page|

This function will return a DataFrame containing 8 columns from the wikipedia table plus a Yahoo column that converts any '.' to '-' to be compatible with the Yahoo Finance API.  

> Example: [symbols_sp500.py](https://github.com/MapleFrogStudio/hobbytrader/tree/main/examples)  

## Maple Frog Studio Github DATASET  
The Maple Frog Studio team hosts predefined lists of stock symbols on a dedicated github [repository](https://github.com/MapleFrogStudio/DATASETS). These lists are not maintained regularly and are provided as is without any garantee of data quality.  

| Folder   | Description   |
|:---      |:---           |
| [STOCK-SYMBOLS](https://github.com/MapleFrogStudio/DATASETS/tree/main/STOCK_SYMBOLS)  | YAHOO : Registry of MFS curated lists of stock symbols as CSV files |
| [STOCK-SYMBOLS](https://github.com/MapleFrogStudio/DATASETS/tree/main/STOCK_SYMBOLS)  | TO_SORT : Raw CSV files downloaded from different sources (No data quality) |
| [DAILY](https://github.com/ranaroussi/yfinance)  | Daily minute price data from Yahoo API, may have duplicate days and symbols, data cleaning is required on load |

The following functions return a Symbols DataFrame with curated Yahoo column that can be passed directly tp the yfinance API.
| Function   | Description   |
|:---      |:---           |
| grab_SP500_from_github_mfs_dataset() | Grabs stock symbols list for S&P500|
| grab_tsx_stocks_from_github_mfs_dataset() | Grabs stock symbols list for the TSX |
| grab_nasdaq_sector_from_github_mfs_dataset(sector='Energy') | Grabs stock symbols list for a sector of the NASDAQ Exchange |

> Example: [symbols_github.py](https://github.com/MapleFrogStudio/hobbytrader/tree/main/examples)
