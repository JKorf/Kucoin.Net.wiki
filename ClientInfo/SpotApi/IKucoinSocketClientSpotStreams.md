### IKucoinSocketClientSpotStreams
`KucoinClient > SpotApi > SpotStreams`  
*[generated documentation]*  
*Spot streams*
  

***

<details>
<summary>
<b>SubscribeToAggregatedOrderBookUpdatesAsync</b>  

[https://docs.kucoin.com/#level-2-market-data](https://docs.kucoin.com/#level-2-market-data)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAggregatedOrderBookUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamOrderBook>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to aggregated order book updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAggregatedOrderBookUpdatesAsync</b>  

[https://docs.kucoin.com/#level-2-market-data](https://docs.kucoin.com/#level-2-market-data)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAggregatedOrderBookUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<KucoinStreamOrderBook>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to aggregated order book updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAllTickerUpdatesAsync</b>  

[https://docs.kucoin.com/#all-symbols-ticker](https://docs.kucoin.com/#all-symbols-ticker)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAllTickerUpdatesAsync(Action<DataEvent<KucoinStreamTick>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates for all symbol tickers*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToBalanceUpdatesAsync</b>  

[https://docs.kucoin.com/#account-balance-notice](https://docs.kucoin.com/#account-balance-notice)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBalanceUpdatesAsync(Action<DataEvent<KucoinBalanceUpdate>> onBalanceChange, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onBalanceChange`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to balance updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToFundingBookUpdatesAsync</b>  

[https://docs.kucoin.com/#order-book-change](https://docs.kucoin.com/#order-book-change)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToFundingBookUpdatesAsync(string currency, Action<DataEvent<KucoinStreamFundingBookUpdate>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`currency`|Currencies to subscribe|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to funding book updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToFundingBookUpdatesAsync</b>  

[https://docs.kucoin.com/#order-book-change](https://docs.kucoin.com/#order-book-change)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToFundingBookUpdatesAsync(IEnumerable<string> currencies, Action<DataEvent<KucoinStreamFundingBookUpdate>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`currencies`|Currencies to subscribe|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to funding book updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToIndexPriceUpdatesAsync</b>  

[https://docs.kucoin.com/#index-price](https://docs.kucoin.com/#index-price)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToIndexPriceUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamIndicatorPrice>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to index price updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToIndexPriceUpdatesAsync</b>  

[https://docs.kucoin.com/#index-price](https://docs.kucoin.com/#index-price)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToIndexPriceUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<KucoinStreamIndicatorPrice>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to index price updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

[https://docs.kucoin.com/#klines](https://docs.kucoin.com/#klines)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(string symbol, KlineInterval interval, Action<DataEvent<KucoinStreamCandle>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to subscribe|
|`interval`|Interval of the klines|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to kline updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMarkPriceUpdatesAsync</b>  

[https://docs.kucoin.com/#mark-price](https://docs.kucoin.com/#mark-price)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMarkPriceUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamIndicatorPrice>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to mark price updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMarkPriceUpdatesAsync</b>  

[https://docs.kucoin.com/#mark-price](https://docs.kucoin.com/#mark-price)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMarkPriceUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<KucoinStreamIndicatorPrice>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to mark price updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMatchEngineUpdatesAsync</b>  

</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMatchEngineUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamMatchEngineUpdate>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*<para>Subscribe to match engine updates. There are different update types with classes derived from <see cref="KucoinStreamOrderBaseUpdate" /></para>*  
*<para><see cref="KucoinStreamMatchEngineUpdate" />: A valid order is received by the matching engine</para>*  
*<para><see cref="KucoinStreamMatchEngineOpenUpdate" />: A limit order is opened on the order book</para>*  
*<para><see cref="KucoinStreamMatchEngineDoneUpdate" />: An order is no longer on the order book</para>*  
*<para><see cref="KucoinStreamMatchEngineMatchUpdate" />: An order is matched with another order</para>*  
*<para><see cref="KucoinStreamMatchEngineChangeUpdate" />: An order is changed (decreased) in quantity</para>*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMatchEngineUpdatesAsync</b>  

</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMatchEngineUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<KucoinStreamMatchEngineUpdate>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*<para>Subscribe to match engine updates. There are different update types with classes derived from <see cref="KucoinStreamOrderBaseUpdate" /></para>*  
*<para><see cref="KucoinStreamMatchEngineUpdate" />: A valid order is received by the matching engine</para>*  
*<para><see cref="KucoinStreamMatchEngineOpenUpdate" />: A limit order is opened on the order book</para>*  
*<para><see cref="KucoinStreamMatchEngineDoneUpdate" />: An order is no longer on the order book</para>*  
*<para><see cref="KucoinStreamMatchEngineMatchUpdate" />: An order is matched with another order</para>*  
*<para><see cref="KucoinStreamMatchEngineChangeUpdate" />: An order is changed (decreased) in quantity</para>*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>  

[https://docs.kucoin.com/#level2-5-best-ask-bid-orders](https://docs.kucoin.com/#level2-5-best-ask-bid-orders)  
[https://docs.kucoin.com/#level2-50-best-ask-bid-orders](https://docs.kucoin.com/#level2-50-best-ask-bid-orders)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(string symbol, int limit, Action<DataEvent<KucoinStreamOrderBookChanged>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe|
|`limit`|The amount of levels to receive, either 5 or 50|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to full order book updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>  

[https://docs.kucoin.com/#level2-5-best-ask-bid-orders](https://docs.kucoin.com/#level2-5-best-ask-bid-orders)  
[https://docs.kucoin.com/#level2-50-best-ask-bid-orders](https://docs.kucoin.com/#level2-50-best-ask-bid-orders)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(IEnumerable<string> symbols, int limit, Action<DataEvent<KucoinStreamOrderBookChanged>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe|
|`limit`|The amount of levels to receive, either 5 or 50|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to full order book updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderUpdatesAsync</b>  

[https://docs.kucoin.com/#private-order-change-events](https://docs.kucoin.com/#private-order-change-events)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderUpdatesAsync(Action<DataEvent<KucoinStreamOrderBaseUpdate>> onOrderData, Action<DataEvent<KucoinStreamOrderMatchUpdate>> onTradeData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onOrderData`|Data handler for order updates|
|`onTradeData`|Data handler for trade updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to order updates for your own orders*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToSnapshotUpdatesAsync</b>  

[https://docs.kucoin.com/#symbol-snapshot](https://docs.kucoin.com/#symbol-snapshot)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToSnapshotUpdatesAsync(string symbolOrMarket, Action<DataEvent<KucoinStreamSnapshot>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbolOrMarket`|The symbol (ie KCS-BTC) or market (ie BTC) to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates for symbol or market snapshots*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToSnapshotUpdatesAsync</b>  

[https://docs.kucoin.com/#symbol-snapshot](https://docs.kucoin.com/#symbol-snapshot)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToSnapshotUpdatesAsync(IEnumerable<string> symbolOrMarkets, Action<DataEvent<KucoinStreamSnapshot>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbolOrMarkets`|The symbols (ie KCS-BTC) or markets (ie BTC) to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates for symbol or market snapshots*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToStopOrderUpdatesAsync</b>  

[https://docs.kucoin.com/#margin-order-done-event](https://docs.kucoin.com/#margin-order-done-event)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToStopOrderUpdatesAsync(Action<DataEvent<KucoinStreamStopOrderUpdateBase>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates for stop orders*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://docs.kucoin.com/#symbol-ticker](https://docs.kucoin.com/#symbol-ticker)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamTick>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates for a symbol ticker*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://docs.kucoin.com/#symbol-ticker](https://docs.kucoin.com/#symbol-ticker)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<KucoinStreamTick>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe to|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates for a symbol ticker*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTradeUpdatesAsync</b>  

[https://docs.kucoin.com/#match-execution-data](https://docs.kucoin.com/#match-execution-data)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamMatch>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to trade updates*  

</p>
</details>
