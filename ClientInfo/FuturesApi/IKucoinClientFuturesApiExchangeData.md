### IKucoinClientFuturesApiExchangeData
`KucoinClient > FuturesApi > ExchangeData`  
*[generated documentation]*  
*Kucoin Futures exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>GetAggregatedFullOrderBookAsync</b>  

[https://docs.kucoin.center/futures/#get-full-order-book-level-2](https://docs.kucoin.center/futures/#get-full-order-book-level-2)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinOrderBook>> GetAggregatedFullOrderBookAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol of the contract|
|`ct`|Cancellation token|

*Get the full order book, aggregated by price*  

</p>
</details>

***

<details>
<summary>
<b>GetAggregatedPartialOrderBookAsync</b>  

[https://docs.kucoin.center/futures/#get-part-order-book-level-2](https://docs.kucoin.center/futures/#get-part-order-book-level-2)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinOrderBook>> GetAggregatedPartialOrderBookAsync(string symbol, int depth, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol of the contract|
|`depth`|Amount of rows in the book, either 20 or 100|
|`ct`|Cancellation token|

*Get the partial order book, aggregated by price*  

</p>
</details>

***

<details>
<summary>
<b>GetContractAsync</b>  

[https://docs.kucoin.center/futures/#get-order-info-of-the-contract](https://docs.kucoin.center/futures/#get-order-info-of-the-contract)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinContract>> GetContractAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol of the contract|
|`ct`|Cancellation token|

*Get a contract*  

</p>
</details>

***

<details>
<summary>
<b>GetCurrentFundingRateAsync</b>  

[https://docs.kucoin.center/futures/#get-current-funding-rate](https://docs.kucoin.center/futures/#get-current-funding-rate)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinFundingRate>> GetCurrentFundingRateAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol of the contract|
|`ct`|Cancellation token|

*Get the current funding rate*  

</p>
</details>

***

<details>
<summary>
<b>GetCurrentMarkPriceAsync</b>  

[https://docs.kucoin.center/futures/#get-current-mark-price](https://docs.kucoin.center/futures/#get-current-mark-price)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinMarkPrice>> GetCurrentMarkPriceAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol of the contract|
|`ct`|Cancellation token|

*Get the current mark price*  

</p>
</details>

***

<details>
<summary>
<b>GetIndexListAsync</b>  

[https://docs.kucoin.center/futures/#get-index-list](https://docs.kucoin.center/futures/#get-index-list)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginatedSlider<KucoinIndex>>> GetIndexListAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? offset, [Optional] int? pageSize, [Optional] bool? forward, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`offset`|Result offset|
|`pageSize`|Size of a page|
|`forward`|Forward or backwards direction|
|`ct`|Cancellation token|

*Get index list*  

</p>
</details>

***

<details>
<summary>
<b>GetInterestRatesAsync</b>  

[https://docs.kucoin.center/futures/#get-interest-rate-list](https://docs.kucoin.center/futures/#get-interest-rate-list)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginatedSlider<KucoinFuturesInterest>>> GetInterestRatesAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? offset, [Optional] int? pageSize, [Optional] bool? forward, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`offset`|Result offset|
|`pageSize`|Size of a page|
|`forward`|Forward or backwards direction|
|`ct`|Cancellation token|

*Get interest rate list*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://docs.kucoin.center/futures/#get-k-line-data-of-contract](https://docs.kucoin.center/futures/#get-k-line-data-of-contract)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinFuturesKline>>> GetKlinesAsync(string symbol, FuturesKlineInterval interval, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol|
|`interval`|Interval of the klines|
|`startTime`|Start time to retrieve klines from|
|`endTime`|End time to retrieve klines for|
|`ct`|Cancellation token|

*Get kline data*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenContractsAsync</b>  

[https://docs.kucoin.center/futures/#get-open-contract-list](https://docs.kucoin.center/futures/#get-open-contract-list)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinContract>>> GetOpenContractsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get open contract list*  

</p>
</details>

***

<details>
<summary>
<b>GetPremiumIndexAsync</b>  

[https://docs.kucoin.center/futures/#get-premium-index](https://docs.kucoin.center/futures/#get-premium-index)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginatedSlider<KucoinPremiumIndex>>> GetPremiumIndexAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? offset, [Optional] int? pageSize, [Optional] bool? forward, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`offset`|Result offset|
|`pageSize`|Size of a page|
|`forward`|Forward or backwards direction|
|`ct`|Cancellation token|

*Get premium index*  

</p>
</details>

***

<details>
<summary>
<b>GetServerTimeAsync</b>  

[https://docs.kucoin.center/futures/#server-time](https://docs.kucoin.center/futures/#server-time)  
</summary>
<p>

```C#  
Task<WebCallResult<DateTime>> GetServerTimeAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the server time*  

</p>
</details>

***

<details>
<summary>
<b>GetServiceStatusAsync</b>  

[https://docs.kucoin.center/futures/#get-the-service-status](https://docs.kucoin.center/futures/#get-the-service-status)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinFuturesServiceStatus>> GetServiceStatusAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the service status*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://docs.kucoin.center/futures/#get-real-time-ticker](https://docs.kucoin.center/futures/#get-real-time-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinFuturesTick>> GetTickerAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol of the contract|
|`ct`|Cancellation token|

*Get the ticker for a contract*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://docs.kucoin.center/futures/#transaction-history](https://docs.kucoin.center/futures/#transaction-history)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinFuturesTrade>>> GetTradeHistoryAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol of the contract|
|`ct`|Cancellation token|

*Get the most recent trades*  

</p>
</details>
