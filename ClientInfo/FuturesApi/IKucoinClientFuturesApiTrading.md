### IKucoinClientFuturesApiTrading
`KucoinClient > FuturesApi > Trading`  
*[generated documentation]*  
*Kucoin Futures trading endpoints, placing and mananging orders.*
  

***

<details>
<summary>
<b>CancelAllOrdersAsync</b>  

[https://docs.kucoin.center/futures/#limit-order-mass-cancelation](https://docs.kucoin.center/futures/#limit-order-mass-cancelation)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrders>> CancelAllOrdersAsync([Optional] string? symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Cancel only orders for this symbol|
|`ct`|Cancellation token|

*Cancel all open orders*  

</p>
</details>

***

<details>
<summary>
<b>CancelAllStopOrdersAsync</b>  

[https://docs.kucoin.center/futures/#stop-order-mass-cancelation](https://docs.kucoin.center/futures/#stop-order-mass-cancelation)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrders>> CancelAllStopOrdersAsync([Optional] string? symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Cancel only orders for this symbol|
|`ct`|Cancellation token|

*Cancel all open stop orders*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://docs.kucoin.center/futures/#cancel-an-order](https://docs.kucoin.center/futures/#cancel-an-order)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrders>> CancelOrderAsync(string orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|Id of the order to cancel|
|`ct`|Cancellation token|

*Cancel an order*  

</p>
</details>

***

<details>
<summary>
<b>GetClosedOrdersAsync</b>  

[https://docs.kucoin.center/futures/#get-list-of-orders-completed-in-24h](https://docs.kucoin.center/futures/#get-list-of-orders-completed-in-24h)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinFuturesOrder>>> GetClosedOrdersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get list of 1000 most recent orders in the last 24 hours*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderAsync</b>  

[https://docs.kucoin.center/futures/#get-details-of-a-single-order](https://docs.kucoin.center/futures/#get-details-of-a-single-order)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinFuturesOrder>> GetOrderAsync(string orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|Id of order to retrieve|
|`ct`|Cancellation token|

*Get details on an order*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderByClientOrderIdAsync</b>  

[https://docs.kucoin.center/futures/#get-details-of-a-single-order](https://docs.kucoin.center/futures/#get-details-of-a-single-order)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinFuturesOrder>> GetOrderByClientOrderIdAsync(string clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|Client order id of order to retrieve|
|`ct`|Cancellation token|

*Get details on an order*  

</p>
</details>

***

<details>
<summary>
<b>GetOrdersAsync</b>  

[https://docs.kucoin.center/futures/#get-order-list](https://docs.kucoin.center/futures/#get-order-list)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinFuturesOrder>>> GetOrdersAsync([Optional] string? symbol, [Optional] OrderStatus? status, [Optional] OrderSide? side, [Optional] OrderType? type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Filter by symbol|
|`status`|Filter by status|
|`side`|Filter by side|
|`type`|Filter by type|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`currentPage`|Current page|
|`pageSize`|Size of a page|
|`ct`|Cancellation token|

*Get list of orders*  

</p>
</details>

***

<details>
<summary>
<b>GetRecentUserTradesAsync</b>  

[https://docs.kucoin.center/futures/#recent-fills](https://docs.kucoin.center/futures/#recent-fills)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinFuturesUserTrade>>> GetRecentUserTradesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get list of 1000 most recent user trades in the last 24 hours*  

</p>
</details>

***

<details>
<summary>
<b>GetUntriggeredStopOrdersAsync</b>  

[https://docs.kucoin.center/futures/#get-untriggered-stop-order-list](https://docs.kucoin.center/futures/#get-untriggered-stop-order-list)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinFuturesOrder>>> GetUntriggeredStopOrdersAsync([Optional] string? symbol, [Optional] OrderSide? side, [Optional] OrderType? type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Filter by symbol|
|`side`|Filter by side|
|`type`|Filter by type|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`currentPage`|Current page|
|`pageSize`|Size of a page|
|`ct`|Cancellation token|

*Get list of untriggered stop orders*  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradesAsync</b>  

[https://docs.kucoin.center/futures/#get-fills](https://docs.kucoin.center/futures/#get-fills)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinFuturesUserTrade>>> GetUserTradesAsync([Optional] string? orderId, [Optional] string? symbol, [Optional] OrderSide? side, [Optional] OrderType? type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|Filter by order id|
|`symbol`|Filter by symbol|
|`side`|Filter by side|
|`type`|Filter by type|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`currentPage`|Current page|
|`pageSize`|Size of a page|
|`ct`|Cancellation token|

*Get list of user trades*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://docs.kucoin.center/futures/#place-an-order](https://docs.kucoin.center/futures/#place-an-order)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinNewOrder>> PlaceOrderAsync(string symbol, OrderSide side, NewOrderType type, int leverage, decimal quantity, [Optional] decimal? price, [Optional] TimeInForce? timeInForce, [Optional] bool? postOnly, [Optional] bool? hidden, [Optional] bool? iceberg, [Optional] decimal? visibleSize, [Optional] string? remark, [Optional] StopType? stopType, [Optional] StopPriceType? stopPriceType, [Optional] decimal? stopPrice, [Optional] bool? reduceOnly, [Optional] bool? closeOrder, [Optional] bool? forceHold, [Optional] string? clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The contract for the order|
|`side`|Side of the order|
|`type`|Type of order|
|`leverage`|Leverage of the order|
|`quantity`|Quantity of contract to buy or sell|
|`price`|Limit price, only for limit orders|
|`timeInForce`|Time in force, only for limit orders|
|`postOnly`|Post only flag, invalid when timeInForce is IOC|
|`hidden`|Orders not displaying in order book. When hidden chose|
|`iceberg`|Only visible portion of the order is displayed in the order book|
|`visibleSize`|The maximum visible size of an iceberg order|
|`remark`|Remark for the order|
|`stopType`||
|`stopPriceType`||
|`stopPrice`|Stop price|
|`reduceOnly`|A mark to reduce the position size only. Set to false by default|
|`closeOrder`|A mark to close the position. Set to false by default. All the positions will be closed if true|
|`forceHold`|A mark to forcely hold the funds for an order, even though it's an order to reduce the position size. This helps the order stay on the order book and not get canceled when the position size changes. Set to false by default|
|`clientOrderId`|Client order id|
|`ct`|Cancellation token|

*Place a new order*  

</p>
</details>
