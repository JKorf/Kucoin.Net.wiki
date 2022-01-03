*[generated documentation]*  
`KucoinClient > FuturesApi `  
*Client for accessing the Kucoin Futures API.*
  
***
*Get the IFuturesClient for this client. This is a common interface which allows for some basic operations without knowing any details of the exchange.*  
**IFuturesClient ComonFuturesClient { get; }**  
***
*Endpoints related to account settings, info or actions*  
**[IKucoinClientFuturesApiAccount](https://github.com/JKorf/Kucoin.Net/wiki/IKucoinClientFuturesApiAccount) Account { get; }**  
***
*Endpoints related to retrieving market and system data*  
**[IKucoinClientFuturesApiExchangeData](https://github.com/JKorf/Kucoin.Net/wiki/IKucoinClientFuturesApiExchangeData) ExchangeData { get; }**  
***
*Endpoints related to orders and trades*  
**[IKucoinClientFuturesApiTrading](https://github.com/JKorf/Kucoin.Net/wiki/IKucoinClientFuturesApiTrading) Trading { get; }**  
