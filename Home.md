![LogoMapleFrogStudio](images/logolandscpape.png "Hobby Trader")

### Welcome to the hobbytrader github wiki  
The place to understand the ongoing evolving hobby trading package  

### Introduction  
The hobby trader package is targeted to hobbyist who want to code in python using a practical project based in the financial world. This project will offer tools to grab historical price data, build local databases and apply technical analysis to try and get buy signals for stocks on the north american exchange market.  

  
### Objectives  
- Learn the basics of stock prices and how to get historical data
- Build a local database with price information
- Add trend analysis, technical analysis indicators or candlestick price patterns to help identify buying opportunities
- Build trading strategies and backtest (from scratch - backtesting packages are complicated)
- Simulate trades using a simple multi-asset portfolio and log the results
- Analyse trades through simulations to improve and optimize strategies
- Implement an automated interface with a broker tool for paper trading (or live trading for the more risk tolerent hobbyists)

### Proposed project structure  
For now, the project structure consists of a DATASET folder and a package folder with modules. The proposed folder hiearchy is shown below:
```
root of prokect folder/
├─ DATASET/
│  ├─ CSV               
│  ├─ PARQUET           
├─ hobbytrader/         
│  ├─ download.py       
│  ├─ scrapper.py       
│  ├─ strategy.py       
│  ├─ symbols.py           
│  ├─ yahoo.py
```

##### Modules overview
| Module    | Status      | Description   |
|:----      |:---         |:---           |
| download  | Ready       | Main historical prices download module using github actions |
| scrapper  | Ready       | Web scrapper to capture lists of symbols |
| strategy  | Not started | Strategy development module (to be defined) |
| symbols   | Ready       | Grabs organized symbols lists from github or other sources |
| yahoo     | Ready       | Wrapper for yahoo finance api to download price data      |


