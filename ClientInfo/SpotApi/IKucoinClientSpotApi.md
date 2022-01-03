*[generated documentation]*  
`KucoinClient > SpotApi `  
*Spot API endpoints*
  
***
*Get the ISpotClient for this client. This is a common interface which allows for some basic operations without knowing any details of the exchange.*  
**ISpotClient ComonSpotClient { get; }**  
***
*Endpoints related to account settings, info or actions*  
**[IKucoinClientSpotApiAccount](https://github.com/JKorf/Kucoin.Net/wiki/IKucoinClientSpotApiAccount) Account { get; }**  
***
*Endpoints related to retrieving market and system data*  
**[IKucoinClientSpotApiExchangeData](https://github.com/JKorf/Kucoin.Net/wiki/IKucoinClientSpotApiExchangeData) ExchangeData { get; }**  
***
*Endpoints related to orders and trades*  
**[IKucoinClientSpotApiTrading](https://github.com/JKorf/Kucoin.Net/wiki/IKucoinClientSpotApiTrading) Trading { get; }**  
