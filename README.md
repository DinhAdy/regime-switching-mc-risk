                                                      Monte Carlo - SQL Version.zip 


SQL-backed VIX regime-switching Monte Carlo simulation engine with factor calibration and market-impact slippage modeling. 


This zip folder contains the database, as well as SQL fetching files. MCDataFetch-SQL.py tells market_db.py to fetch those stock data, dumps it into an SQL file. It is simply to determine what tickers to determine what kind of data it should fetch. 


market_db.py does all the work of fetching it, MCDataFetch-SQL.py is the human interaction version. I have also updated it so that it fetches all of the historical data to simulate panic, making the portfolio VaR values very realistic and brutal because I have taken into account black swan events(catastrophic crashes in the stock market). 


As noted in the file header, this requires Python 3.13 or lower to run. KEEP IN MIND THAT ALL OF THESE ARE SELF-BOOTSTRAPPING, MEANING THAT NOTHING IS NEEDED OTHER THAN PYTHON. IT WILL AUTOMATICALLY BOOTSTRAP PIP AND ALL THE REQUIRED IMPORTS FOR YOU. But if you want to manually install it and want full control over the code, delete the big chunk of pip bootstrapping code at the top and refer to requirements.txt for the required installment and run: 


cd "MC(SQL)"


pip install -r requirements.txt


Also, if you want to see an example of the output for Monte Carlo - SQL Version, go here 


**[Example Output](MC(SQL)/Example-Output)** 


This project was architected, directed, and validated by the author, with AI-assisted coding tools (such as GitHub Copilot / LLMs) used to accelerate boilerplate implementation, NumPy vectorization, and code refactoring. All quantitative modeling choices, statistical assumptions, and system trade-offs were independently verified and stress-tested by the author.


Thanks for checking it out. Enjoy!
