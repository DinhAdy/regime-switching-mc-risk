
SQL-backed VIX regime-switching Monte Carlo simulation engine with factor calibration and market-impact slippage modeling. 


                                                      Monte Carlo - SQL Version.zip 


This zip folder contains the database, as well as SQL fetching files. MCDataFetch-SQL.py tells market_db.py to fetch those stock data, dumps it into an SQL file. It is simply to determine what tickers to determine what kind of data it should fetch. 


market_db.py does all the work of fetching it, MCDataFetch-SQL.py is the human interaction version. I have also updated it so that it fetches all of the historical data to simulate panic, making the portfolio VaR values very realistic and brutal because I have taken into account black swan events(catastrophic crashes in the stock market). 


KEEP IN MIND THAT ALL OF THESE ARE SELF-BOOTSTRAPPING, MEANING THAT NOTHING IS NEEDED OTHER THAN THE BASE PYTHON APP. IT WILL AUTOMATICALLY BOOTSTRAP PIP AND ALL THE REQUIRED IMPORTS FOR YOU 


Also, if you want to see an example of the output for Monte Carlo - SQL Version, go here 


* **[Example Output](MC(SQL)/Example-Output):** Core VIX regime-switching simulation script.


Thanks for checking it out. Enjoy!
