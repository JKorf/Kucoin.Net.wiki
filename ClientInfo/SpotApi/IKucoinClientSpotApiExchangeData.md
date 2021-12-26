### IKucoinClientSpotApiExchangeData
`KucoinClient > SpotApi > ExchangeData`  
*[generated documentation]*  
*Kucoin Spot exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>Get24HourStatsAsync</b>  

[https://docs.kucoin.com/#get-24hr-stats](https://docs.kucoin.com/#get-24hr-stats)  
</summary>
<p>

```C#  
Task<WebCallResult<Kucoin24HourStat>> Get24HourStatsAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get stats for|
|`ct`|Cancellation token|

*Gets the 24 hour stats of a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetAggregatedFullOrderBookAsync</b>  

[https://docs.kucoin.com/#get-full-order-book-aggregated](https://docs.kucoin.com/#get-full-order-book-aggregated)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinOrderBook>> GetAggregatedFullOrderBookAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get order book for|
|`ct`|Cancellation token|

*Get a full aggregated order book for a symbol. Orders for the same price are combined.*  

</p>
</details>

***

<details>
<summary>
<b>GetAggregatedPartialOrderBookAsync</b>  

[https://docs.kucoin.com/#get-part-order-book-aggregated](https://docs.kucoin.com/#get-part-order-book-aggregated)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinOrderBook>> GetAggregatedPartialOrderBookAsync(string symbol, int limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get order book for|
|`limit`|The limit of results (20 / 100)|
|`ct`|Cancellation token|

*Get a partial aggregated order book for a symbol. Orders for the same price are combined and amount results are limited.*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetAsync</b>  

[https://docs.kucoin.com/#get-currency-detail](https://docs.kucoin.com/#get-currency-detail)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinAsset>> GetAssetAsync(string asset, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get|
|`ct`|Cancellation token|

*Get info on a specific asset*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetsAsync</b>  

[https://docs.kucoin.com/#get-currencies](https://docs.kucoin.com/#get-currencies)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinAsset>>> GetAssetsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of supported currencies*  

</p>
</details>

***

<details>
<summary>
<b>GetFiatPricesAsync</b>  

[https://docs.kucoin.com/#get-fiat-price](https://docs.kucoin.com/#get-fiat-price)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, decimal>>> GetFiatPricesAsync([Optional] string? fiatBase, [Optional] IEnumerable<string>? assets, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fiatBase`|The three letter code of the fiat to convert to. Defaults to USD|
|`assets`|The assets to get price for. Defaults to all|
|`ct`|Cancellation token|

*Gets a list of prices for all*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://docs.kucoin.com/#get-klines](https://docs.kucoin.com/#get-klines)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinKline>>> GetKlinesAsync(string symbol, KlineInterval interval, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get klines for|
|`interval`|The interval of a kline|
|`startTime`|The start time of the data|
|`endTime`|The end time of the data|
|`ct`|Cancellation token|

*Get kline data for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetMarketsAsync</b>  

[https://docs.kucoin.com/#get-market-list](https://docs.kucoin.com/#get-market-list)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<string>>> GetMarketsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of supported markets*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<KucoinFullOrderBook>> GetOrderBookAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get order book for|
|`ct`|Cancellation token|

*Get a full order book for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetServerTimeAsync</b>  

[https://docs.kucoin.com/#server-time](https://docs.kucoin.com/#server-time)  
</summary>
<p>

```C#  
Task<WebCallResult<DateTime>> GetServerTimeAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the server time*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolsAsync</b>  

[https://docs.kucoin.com/#get-symbols-list](https://docs.kucoin.com/#get-symbols-list)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinSymbol>>> GetSymbolsAsync([Optional] string? market, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`market`|Only get symbols for a specific market, for example 'ALTS'|
|`ct`|Cancellation token|

*Gets a list of symbols supported by the server*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://docs.kucoin.com/#get-ticker](https://docs.kucoin.com/#get-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinTick>> GetTickerAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get info for|
|`ct`|Cancellation token|

*Gets ticker info of a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetTickersAsync</b>  

[https://docs.kucoin.com/#get-all-tickers](https://docs.kucoin.com/#get-all-tickers)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinTicks>> GetTickersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the ticker for all trading pairs*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://docs.kucoin.com/#get-trade-histories](https://docs.kucoin.com/#get-trade-histories)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinTrade>>> GetTradeHistoryAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get trade history for|
|`ct`|Cancellation token|

*Gets the recent trade history for a symbol*  

</p>
</details>
