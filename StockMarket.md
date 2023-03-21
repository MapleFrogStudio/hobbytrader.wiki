Before going further we recommend reading and understanding some basic concepts on investing, trading and the stock market:
|Subject|Title|
|:-- |:-- |
|Stock Exchanges | [Getting to know the Stock Echanges](https://www.investopedia.com/articles/basics/04/092404.asp) |
|Investing| [How to invest in Stocks...](https://www.investopedia.com/articles/basics/06/invest1000.asp)|
|Trading| [The basics of trading](https://www.investopedia.com/investing/basics-trading-stock-know-your-orders/)|
|Investing vs Trading| [What's the difference](https://www.investopedia.com/ask/answers/12/difference-investing-trading.asp)|
|Candelstick charts|[Definition and Basics Explained](https://www.investopedia.com/terms/c/candlestick.asp)|  

### Symbols  
This package will use ticker symbols to obtain historical price data (explained later). These stock symbols are not static and change avery day, every week, new symbols are added to exchanges and some symbols are delisted from exchanges.  
  
This packages use static lists of ticker symbols available on Maple Frog Studio's DATASET github repository. These lists are not live trading quality data, they are maintained on a random basis and must be used solely for learning and practice purposes.  

Yahoo finance lists information for many exchanges in the world so some symbols need to be appended with a suffix for the targeted exchange. See the list in this [knowledge base](https://help.yahoo.com/kb/SLN2310.html) hosted on yahoo help.

|Country|Exchange|Suffix|
|:-- |:-- |:-- |
| USA | Nasdaq (NASDAQ) | No suffix required |
| USA | New York Stock Exchange (NYSE) | No suffix required |
| Canada | Toronto STock Exchange (TSX) | .TO |
| Canada | TSX Venture Exchange (TSXV) | .V |
| United Kingdom | London Stock Exchange (LSE) | .L |
| Australia | Australian Stock Exchange (ASX) | .AX |  
  
One important point to note if any stock symbols have a perido (.) they must be replaced with an hyphen (-)  

### Prices  
Since stock market prices fluctuate all the time during trading hours including [pre-market and after-market trading periods](https://www.investopedia.com/ask/answers/06/preaftermarket.asp) prices are presented using the following format :

|Datetime            |Open        |High        |Low         |Close       |Adj Close   |Volume   |
|:--                 |:--         |:--         |:--         |:--         |:--         |:--      |
|2023-03-17 09:30:00 | 184.514999 | 185.399994 | 184.260101 | 185.274994 | 185.274994 | 5374463 |
|2023-03-17 09:31:00 | 185.285004 | 185.589996 | 184.949997 | 185.324997 | 185.324997 |  655249 |
|2023-03-17 09:32:00 | 185.289993 | 186.219894 | 185.077103 | 185.119904 | 185.119904 |  847800 |
|2023-03-17 09:33:00 | 185.095001 | 185.309998 | 184.399994 | 184.860001 | 184.860001 |  628334 |
|2023-03-17 09:34:00 | 184.854996 | 185.050003 | 183.889999 | 183.970093 | 183.970093 |  677103 |
|...                 |        ... |        ... |        ... |        ... |        ... |     ... |
|2023-03-17 15:55:00 | 180.000000 | 180.449997 | 180.000000 | 180.250000 | 180.250000 |  669751 |
|2023-03-17 15:56:00 | 180.250000 | 180.369995 | 179.931000 | 180.035004 | 180.035004 |  440416 |
|2023-03-17 15:57:00 | 180.039993 | 180.259995 | 179.964996 | 180.059998 | 180.059998 |  412399 |
|2023-03-17 15:58:00 | 180.059998 | 180.130005 | 179.990005 | 180.000000 | 180.000000 |  433365 |
|2023-03-17 15:59:00 | 180.000000 | 180.110001 | 179.960007 | 180.110001 | 180.110001 | 1163438 |
  
A candlestick is a grapĥical representation of the day's (or any timeframe) Open, High, Low, Close prices.  
![CandleSticks](images/candlesticks.PNG "Candlesticks")  

Green Candles represent days when price went up.
Red Candles represent days when price went down.
A candlestick chart displays a candle for every day of trading, the display of multiple candles on a chart shows trends in price movement.  

One popular online charting platform is [TradingView](https://www.tradingview.com/chart/) where the price of Apple's stock should look like this.
![TradingViewAAPL](images/tradingview-appl.png)  

### Candlesticks  
<table border="0">

 <tr>
    <td>
        <img src="images/candlestick.png" width="500px">
    </td>
    <td>
    Candlesticks always have on opening price for the day. If trading during closed above the opening price, the candle is green, if the trading during during the day close below the opening price the candle will be red
    </td>
 </tr>
</table>

