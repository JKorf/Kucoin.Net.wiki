### IKucoinClientSpotApiTrading
*Kucoin Spot trading endpoints, placing and mananging orders.*
  

***

<details>
<summary>
<b>CancelAllOrdersAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrders>> CancelAllOrdersAsync([Optional] string? symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Only cancel orders for this symbol|
|`ct`|Cancellation token|

*Cancel all open orders*  

[https://docs.kucoin.com/#cancel-all-orders](https://docs.kucoin.com/#cancel-all-orders)  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrders>> CancelOrderAsync(string orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order to cancel|
|`ct`|Cancellation token|

*Cancel an order*  

[https://docs.kucoin.com/#cancel-an-order](https://docs.kucoin.com/#cancel-an-order)  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderByClientOrderIdAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrder>> CancelOrderByClientOrderIdAsync(string clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|The client order id of the order to cancel|
|`ct`|Cancellation token|

*Cancel an order*  

[https://docs.kucoin.com/#cancel-single-order-by-clientoid](https://docs.kucoin.com/#cancel-single-order-by-clientoid)  

</p>
</details>

***

<details>
<summary>
<b>CancelStopOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrders>> CancelStopOrderAsync(string orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|Order id|
|`ct`|Cancellation token|

*Cancel a stop order by order id*  

[https://docs.kucoin.com/#cancel-an-order-2](https://docs.kucoin.com/#cancel-an-order-2)  

</p>
</details>

***

<details>
<summary>
<b>CancelStopOrderByClientOrderIdAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrder>> CancelStopOrderByClientOrderIdAsync(string clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|The client order id|
|`ct`|Cancellation token|

*Cancel a stop order by client order id*  

[https://docs.kucoin.com/#cancel-single-order-by-clientoid-2](https://docs.kucoin.com/#cancel-single-order-by-clientoid-2)  

</p>
</details>

***

<details>
<summary>
<b>CancelStopOrdersAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinCanceledOrders>> CancelStopOrdersAsync([Optional] string? symbol, [Optional] IEnumerable<string>? orderIds, [Optional] TradeType? tradeType, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to cancel orders on|
|`orderIds`|Order ids of the orders to cancel|
|`tradeType`|Trade type|
|`ct`|Cancellation token|

*Cancel all stop orders fitting the provided parameters*  

[https://docs.kucoin.com/#cancel-orders](https://docs.kucoin.com/#cancel-orders)  

</p>
</details>

***

<details>
<summary>
<b>GetBorrowOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinBorrowOrder>> GetBorrowOrderAsync(string orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The order id of the borrow order|
|`ct`|Cancellation token|

*Get info on a specific borrow order*  

[https://docs.kucoin.com/#get-borrow-order](https://docs.kucoin.com/#get-borrow-order)  

</p>
</details>

***

<details>
<summary>
<b>GetHistoricalOrdersAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinHistoricalOrder>>> GetHistoricalOrdersAsync([Optional] string? symbol, [Optional] OrderSide? side, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Filter list by symbol|
|`side`|Filter list by order side|
|`startTime`|Filter list by start time|
|`endTime`|Filter list by end time|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of historical orders*  

[https://docs.kucoin.com/#get-v1-historical-orders-list](https://docs.kucoin.com/#get-v1-historical-orders-list)  

</p>
</details>

***

<details>
<summary>
<b>GetOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinOrder>> GetOrderAsync(string orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order|
|`ct`|Cancellation token|

*Get info on a specific order*  

[https://docs.kucoin.com/#get-an-order](https://docs.kucoin.com/#get-an-order)  

</p>
</details>

***

<details>
<summary>
<b>GetOrderByClientOrderIdAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinOrder>> GetOrderByClientOrderIdAsync(string clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|The client order id of the order|
|`ct`|Cancellation token|

*Get info on a specific order*  

[https://docs.kucoin.com/#get-single-active-order-by-clientoid](https://docs.kucoin.com/#get-single-active-order-by-clientoid)  

</p>
</details>

***

<details>
<summary>
<b>GetOrdersAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinOrder>>> GetOrdersAsync([Optional] string? symbol, [Optional] OrderSide? side, [Optional] OrderType? type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] OrderStatus? status, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Filter list by symbol|
|`side`|Filter list by order side|
|`type`|Filter list by order type|
|`startTime`|Filter list by start time|
|`endTime`|Filter list by end time|
|`status`|Filter list by order status. Defaults to done|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of orders*  

[https://docs.kucoin.com/#list-orders](https://docs.kucoin.com/#list-orders)  

</p>
</details>

***

<details>
<summary>
<b>GetRecentOrdersAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinOrder>>> GetRecentOrdersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of max 1000 orders in the last 24 hours*  

[https://docs.kucoin.com/#get-v1-historical-orders-list](https://docs.kucoin.com/#get-v1-historical-orders-list)  

</p>
</details>

***

<details>
<summary>
<b>GetRecentUserTradesAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinUserTrade>>> GetRecentUserTradesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of max 1000 fills in the last 24 hours*  

[https://docs.kucoin.com/#recent-fills](https://docs.kucoin.com/#recent-fills)  

</p>
</details>

***

<details>
<summary>
<b>GetStopOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinStopOrder>> GetStopOrderAsync(string orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|Order id|
|`ct`|Cancellation token|

*Get a stop order by id*  

[https://docs.kucoin.com/#get-single-order-info](https://docs.kucoin.com/#get-single-order-info)  

</p>
</details>

***

<details>
<summary>
<b>GetStopOrderByClientOrderIdAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinStopOrder>>> GetStopOrderByClientOrderIdAsync(string clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|The client order id|
|`ct`|Cancellation token|

*Get a stop order by client order id*  

[https://docs.kucoin.com/#get-single-order-by-clientoid](https://docs.kucoin.com/#get-single-order-by-clientoid)  

</p>
</details>

***

<details>
<summary>
<b>GetStopOrdersAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinStopOrder>>> GetStopOrdersAsync([Optional] bool? activeOrders, [Optional] string? symbol, [Optional] OrderSide? side, [Optional] OrderType? type, [Optional] TradeType? tradeType, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] IEnumerable<string>? orderIds, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`activeOrders`|True to return active orders, false for completed orders|
|`symbol`|Symbol of the orders|
|`side`|Side of the orders|
|`type`|Type of the orders|
|`tradeType`|Trade type|
|`startTime`|Filter list by start time|
|`endTime`|Filter list by end time|
|`orderIds`|Filter list by order ids|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Get a list of stop orders fitting the provided parameters*  

[https://docs.kucoin.com/#list-stop-orders](https://docs.kucoin.com/#list-stop-orders)  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradesAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinUserTrade>>> GetUserTradesAsync([Optional] string? symbol, [Optional] OrderSide? side, [Optional] OrderType? type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] string? orderId, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Filter list by symbol|
|`side`|Filter list by order side|
|`type`|Filter list by order type|
|`startTime`|Filter list by start time|
|`endTime`|Filter list by end time|
|`orderId`|Filter list by order id|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of fills*  

[https://docs.kucoin.com/#list-fills](https://docs.kucoin.com/#list-fills)  

</p>
</details>

***

<details>
<summary>
<b>PlaceBorrowOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinNewBorrowOrder>> PlaceBorrowOrderAsync(string asset, BorrowOrderType type, decimal quantity, [Optional] decimal? maxRate, [Optional] string? term, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Currency to Borrow e.g USDT etc|
|`type`|The type of the order (FOK, IOC)|
|`quantity`|Total size|
|`maxRate`|The max interest rate. All interest rates are acceptable if this field is left empty|
|`term`|term (Unit: Day). All terms are acceptable if this field is left empty. Please note to separate the terms via comma. For example, 7,14,28|
|`ct`|Cancellation token|

*Places a Borrow order*  

[https://docs.kucoin.com/#post-borrow-order](https://docs.kucoin.com/#post-borrow-order)  

</p>
</details>

***

<details>
<summary>
<b>PlaceMarginOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinNewMarginOrder>> PlaceMarginOrderAsync(string symbol, OrderSide side, NewOrderType type, [Optional] decimal? price, [Optional] decimal? quantity, [Optional] decimal? quoteQuantity, [Optional] TimeInForce? timeInForce, [Optional] TimeSpan? cancelAfter, [Optional] bool? postOnly, [Optional] bool? hidden, [Optional] bool? iceBerg, [Optional] decimal? visibleIceBergSize, [Optional] string? remark, [Optional] MarginMode? marginMode, [Optional] bool? autoBorrow, [Optional] SelfTradePrevention? selfTradePrevention, [Optional] string? clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`side`|The side((buy or sell) of the order|
|`type`|The type of the order|
|`price`|The price of the order. Only valid for limit orders.|
|`quantity`|Quantity of base asset to buy or sell of the order|
|`quoteQuantity`|The quote quantity to use for the order. Only valid for market orders. If used, quantity needs to be empty|
|`timeInForce`|The time the order is in force|
|`cancelAfter`|Cancel after a time|
|`postOnly`|Order is post only|
|`hidden`|Order is hidden|
|`iceBerg`|Order is an iceberg order|
|`visibleIceBergSize`|The maximum visible size of an iceberg order|
|`remark`|Remark on the order|
|`marginMode`|The type of trading, including 'cross' and 'isolated'|
|`autoBorrow`|Auto-borrow to place order.|
|`selfTradePrevention`|Self trade prevention setting|
|`clientOrderId`|Client order id|
|`ct`|Cancellation token|

*Places a margin order*  

[https://docs.kucoin.com/#place-a-margin-order](https://docs.kucoin.com/#place-a-margin-order)  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinNewOrder>> PlaceOrderAsync(string symbol, OrderSide side, NewOrderType type, [Optional] decimal? quantity, [Optional] decimal? price, [Optional] decimal? quoteQuantity, [Optional] TimeInForce? timeInForce, [Optional] TimeSpan? cancelAfter, [Optional] bool? postOnly, [Optional] bool? hidden, [Optional] bool? iceBerg, [Optional] decimal? visibleIceBergSize, [Optional] string? remark, [Optional] string? clientOrderId, [Optional] SelfTradePrevention? selfTradePrevention, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`side`|The side of the order|
|`type`|The type of the order|
|`quantity`|The quantity of the order|
|`price`|The price of the order. Only valid for limit orders.|
|`quoteQuantity`|The quote quantity to use for the order. Only valid for market orders. If used, quantity needs to be empty|
|`timeInForce`|The time the order is in force|
|`cancelAfter`|Cancel after a time|
|`postOnly`|Order is post only|
|`hidden`|Order is hidden|
|`iceBerg`|Order is an iceberg order|
|`visibleIceBergSize`|The maximum visible size of an iceberg order|
|`remark`|Remark on the order|
|`clientOrderId`|Client order id|
|`selfTradePrevention`|Self trade prevention setting|
|`ct`|Cancellation token|

*Places an order*  

[https://docs.kucoin.com/#place-a-new-order](https://docs.kucoin.com/#place-a-new-order)  

</p>
</details>

***

<details>
<summary>
<b>PlaceStopOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<KucoinNewOrder>> PlaceStopOrderAsync(string symbol, OrderSide orderSide, NewOrderType orderType, StopCondition stopCondition, decimal stopPrice, [Optional] string? remark, [Optional] SelfTradePrevention? selfTradePrevention, [Optional] TradeType? tradeType, [Optional] decimal? price, [Optional] decimal? quantity, [Optional] TimeInForce? timeInForce, [Optional] DateTime? cancelAfter, [Optional] bool? postOnly, [Optional] bool? hidden, [Optional] bool? iceberg, [Optional] decimal? visibleSize, [Optional] string? clientOrderId, [Optional] decimal? quoteQuantity, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderSide`|The side of the order|
|`orderType`|The type of the order|
|`stopCondition`|Stop price condition|
|`stopPrice`|Price to trigger the order placement|
|`remark`|Remark on the order|
|`selfTradePrevention`|Self trade prevention setting|
|`tradeType`|Trade type|
|`price`|The price of the order. Only valid for limit orders.|
|`quantity`|The quantity of the order|
|`timeInForce`|The time the order is in force|
|`cancelAfter`|Cancel after a time|
|`postOnly`|Order is post only|
|`hidden`|Order is hidden|
|`iceberg`|Order is an iceberg order|
|`visibleSize`|The maximum visible size of an iceberg order|
|`clientOrderId`|Client order id|
|`quoteQuantity`|The funds to use for the order. Only valid for market orders. If used, quantity needs to be empty|
|`ct`|Cancellation token|

*Place a new stop order*  

[https://docs.kucoin.com/#place-a-new-order-2](https://docs.kucoin.com/#place-a-new-order-2)  

</p>
</details>

***

<details>
<summary>
<b>RepaySingleBorrowOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult> RepaySingleBorrowOrderAsync(string asset, string tradeId, decimal quantity, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset to Pay e.g USDT etc|
|`tradeId`|Trade ID of borrow order|
|`quantity`|Repayment size|
|`ct`|Cancellation token|

*Repay a Single Order*  

[https://docs.kucoin.com/#repay-a-single-order](https://docs.kucoin.com/#repay-a-single-order)  

</p>
</details>
