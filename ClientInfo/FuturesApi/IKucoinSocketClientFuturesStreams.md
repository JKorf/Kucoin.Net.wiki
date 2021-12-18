### IKucoinSocketClientFuturesStreams
*Futures streams*
  

***

<details>
<summary>
<b>SubscribeTo24HourSnapshotUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeTo24HourSnapshotUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamTransactionStatisticsUpdate>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to snapshot updates*  

[https://docs.kucoin.cloud/futures/#transaction-statistics-timer-event](https://docs.kucoin.cloud/futures/#transaction-statistics-timer-event)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToBalanceUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBalanceUpdatesAsync(Action<DataEvent<KucoinStreamOrderMarginUpdate>> onOrderMarginUpdate, Action<DataEvent<KucoinStreamFuturesBalanceUpdate>> onBalanceUpdate, Action<DataEvent<KucoinStreamFuturesWithdrawableUpdate>> onWithdrawableUpdate, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onOrderMarginUpdate`|Data handler for order margin updates|
|`onBalanceUpdate`|Data handler for balance updates|
|`onWithdrawableUpdate`|Data handler for withdrawable funds updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to wallet updates*  

[https://docs.kucoin.cloud/futures/#account-balance-events](https://docs.kucoin.cloud/futures/#account-balance-events)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMarketUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMarketUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamFuturesMarkIndexPrice>> onMarkIndexPriceUpdate, Action<DataEvent<KucoinStreamFuturesFundingRate>> onFundingRateUpdate, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe|
|`onMarkIndexPriceUpdate`|Mark/Index price update handler|
|`onFundingRateUpdate`|Funding price update handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to market data updates*  

[https://docs.kucoin.cloud/futures/#contract-market-data](https://docs.kucoin.cloud/futures/#contract-market-data)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(string symbol, Action<DataEvent<KucoinFuturesOrderBookChange>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to full order book updates*  

[https://docs.kucoin.cloud/futures/#level-2-market-data](https://docs.kucoin.cloud/futures/#level-2-market-data)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderUpdatesAsync(string? symbol, Action<DataEvent<KucoinStreamFuturesOrderUpdate>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|[Optional] Symbol|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to order updates*  

[https://docs.kucoin.cloud/futures/#trade-orders](https://docs.kucoin.cloud/futures/#trade-orders)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToPartialOrderBookUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToPartialOrderBookUpdatesAsync(string symbol, int limit, Action<DataEvent<KucoinStreamOrderBookChanged>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe|
|`limit`|The amount of levels to receive, either 5 or 50|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to partial order book updates*  

[https://docs.kucoin.cloud/futures/#message-channel-for-the-5-best-ask-bid-full-data-of-level-2](https://docs.kucoin.cloud/futures/#message-channel-for-the-5-best-ask-bid-full-data-of-level-2)  
[https://docs.kucoin.cloud/futures/#message-channel-for-the-50-best-ask-bid-full-data-of-level-2](https://docs.kucoin.cloud/futures/#message-channel-for-the-50-best-ask-bid-full-data-of-level-2)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToPositionUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToPositionUpdatesAsync(string symbol, Action<DataEvent<KucoinPositionUpdate>> onPositionUpdate, Action<DataEvent<KucoinPositionMarkPriceUpdate>> onMarkPriceUpdate, Action<DataEvent<KucoinPositionFundingSettlementUpdate>> onFundingSettlementUpdate, Action<DataEvent<KucoinPositionRiskAdjustResultUpdate>> onRiskAdjustUpdate, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol|
|`onPositionUpdate`|Handler for position changes|
|`onMarkPriceUpdate`|Handler for update when position change due to mark price changes|
|`onFundingSettlementUpdate`|Handler for funding settlement updates|
|`onRiskAdjustUpdate`|Handler for risk adjust updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to position updates*  

[https://docs.kucoin.cloud/futures/#position-change-events](https://docs.kucoin.cloud/futures/#position-change-events)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToStopOrderUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToStopOrderUpdatesAsync(Action<DataEvent<KucoinStreamStopOrderUpdateBase>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to stop order updates*  

[https://docs.kucoin.cloud/futures/#stop-order-lifecycle-event](https://docs.kucoin.cloud/futures/#stop-order-lifecycle-event)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToSystemAnnouncementsAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToSystemAnnouncementsAsync(Action<DataEvent<KucoinContractAnnouncement>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe system announcement*  

[https://docs.kucoin.cloud/futures/#system-annoucements](https://docs.kucoin.cloud/futures/#system-annoucements)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamFuturesTick>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to ticker updates*  

[https://docs.kucoin.cloud/futures/#get-real-time-symbol-ticker](https://docs.kucoin.cloud/futures/#get-real-time-symbol-ticker)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTradeUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(string symbol, Action<DataEvent<KucoinStreamFuturesMatch>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe on|
|`onData`|The data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to trade updates*  

[https://docs.kucoin.cloud/futures/#execution-data](https://docs.kucoin.cloud/futures/#execution-data)  

</p>
</details>
