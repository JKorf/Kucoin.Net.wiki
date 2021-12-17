There are a decent amount of breaking changes when moving from version 3.x.x to version 4.x.x. Although the interface has changed, the available endpoints/information have not, so there should be no need to completely rewrite your program.
Most endpoints are now available under a slightly different name or path, and most data models have remained the same, barring a few renames.
In this document most changes will be described. If you have any other questions or issues when updating, feel free to open an issue.

### Client options
*V3*
````C#
TODO
````

*V4*
````C#
var kucoinClient = new KucoinClient(new KucoinClientOptions()
{
	LogLevel = LogLevel.Trace,
	SpotApiOptions = new KucoinRestApiClientOptions
	{
		ApiCredentials = new KucoinApiCredentials("API-KEY", "API-SECRET", "API-PASSPHRASE")
	},
	FuturesApiOptions = new KucoinRestApiClientOptions
	{
		ApiCredentials = new KucoinApiCredentials("API-KEY", "API-SECRET", "API-PASSPHRASE")
	},
});
````

### Client structure
*V3*
````C#
TODO
````

*V4*  
````C#
var accounts = await kucoinClient.SpotApi.Account.GetAccountsAsync();
var withdrawals = await kucoinClient.SpotApi.Account.GetWithdrawalsAsync();

var tickers = await kucoinClient.SpotApi.ExchangeData.GetTickersAsync();
var symbols = await kucoinClient.SpotApi.ExchangeData.GetSymbolsAsync();

var order = await kucoinClient.SpotApi.Trading.PlaceOrderAsync();
var trades = await kucoinClient.SpotApi.Trading.GetUserTradesAsync();
````

### Enum names
*V3*  
`KucoinOrderSide, KucoinKlineInterval`, etc  

*V4*  
`OrderSide, KlineInterval`

### Definitions
Some names have been changed to a common definition. This includes where the name is part of a bigger name  
`Currency` -> `Asset`, includes `BaseCurreny` -> `BaseAsset`, `SettlementCurrency` -> `SettlementAsset`, etc  
`Size/Amount` -> `Quantity`, includes `WithdrawMinSize` -> `WithdrawMinQuantity`  
`Open/High/Low/Close` -> `OpenPrice/HighPrice/LowPrice/ClosePrice`  
`BestAsk/BestBid` -> `BestAskPrice/BestBidPrice`  
`VolumeValue` -> `QuoteVolume`  
`DealQuantity`  -> `QuantityFilled`  
`Chain` -> `Network`  

Some names have slightly changed to be consistent across different libraries   
`RemainingQuantity` -> `QuantityRemaining`  
`OrderId` -> `Id` (on a `KucoinOrder` model)  