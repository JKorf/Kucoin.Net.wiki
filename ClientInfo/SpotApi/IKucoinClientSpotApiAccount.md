### IKucoinClientSpotApiAccount
`KucoinClient > SpotApi > Account`  
*[generated documentation]*  
*Kucoin Spot account endpoints. Account endpoints include balance info, withdraw/deposit info and requesting and account settings*
  

***

<details>
<summary>
<b>CancelWithdrawalAsync</b>  

[https://docs.kucoin.com/#cancel-withdrawal](https://docs.kucoin.com/#cancel-withdrawal)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> CancelWithdrawalAsync(string withdrawalId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`withdrawalId`|The id of the withdrawal to cancel|
|`ct`|Cancellation token|

*Cancel a withdrawal*  

</p>
</details>

***

<details>
<summary>
<b>CreateAccountAsync</b>  

[https://docs.kucoin.com/#create-an-account](https://docs.kucoin.com/#create-an-account)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinNewAccount>> CreateAccountAsync(AccountType type, string asset, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`type`|The type of the account|
|`asset`|The asset of the account|
|`ct`|Cancellation token|

*Create a new account*  

</p>
</details>

***

<details>
<summary>
<b>CreateDepositAddressAsync</b>  

[https://docs.kucoin.com/#create-deposit-address](https://docs.kucoin.com/#create-deposit-address)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinDepositAddress>> CreateDepositAddressAsync(string asset, [Optional] string? network, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset create the address for|
|`network`|The network to create the address for|
|`ct`|Cancellation token|

*Creates a new deposit address for an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountAsync</b>  

[https://docs.kucoin.com/#get-an-account](https://docs.kucoin.com/#get-an-account)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinAccountSingle>> GetAccountAsync(string accountId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountId`|The id of the account to get|
|`ct`|Cancellation token|

*Get a specific account*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountLedgerAsync</b>  

[https://docs.kucoin.com/#get-account-ledgers-deprecated](https://docs.kucoin.com/#get-account-ledgers-deprecated)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinAccountActivity>>> GetAccountLedgerAsync(string accountId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountId`|The account id to get the activities for|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of account activity*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountLedgersAsync</b>  

[https://docs.kucoin.com/#get-account-ledgers](https://docs.kucoin.com/#get-account-ledgers)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinAccountActivity>>> GetAccountLedgersAsync([Optional] string? asset, [Optional] AccountDirection? direction, [Optional] BizType? bizType, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to retrieve activity or null|
|`direction`|Side|
|`bizType`|Business type|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of account activity*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountsAsync</b>  

[https://docs.kucoin.com/#list-accounts](https://docs.kucoin.com/#list-accounts)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinAccount>>> GetAccountsAsync([Optional] string? asset, [Optional] AccountType? accountType, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Get the accounts for a specific asset|
|`accountType`|Filter on type of account|
|`ct`|Cancellation token|

*Gets a list of accounts*  

</p>
</details>

***

<details>
<summary>
<b>GetBasicUserFeeAsync</b>  

[https://docs.kucoin.com/#basic-user-fee](https://docs.kucoin.com/#basic-user-fee)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinUserFee>> GetBasicUserFeeAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the basic user fees*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositAddressAsync</b>  

[https://docs.kucoin.com/#get-deposit-address](https://docs.kucoin.com/#get-deposit-address)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinDepositAddress>> GetDepositAddressAsync(string asset, [Optional] string? network, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get the address for|
|`network`|The network to get the address for|
|`ct`|Cancellation token|

*Gets the deposit address for an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositAddressesAsync</b>  

[https://docs.kucoin.com/#get-deposit-addresses-v2](https://docs.kucoin.com/#get-deposit-addresses-v2)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinDepositAddress>>> GetDepositAddressesAsync(string asset, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get the address for|
|`ct`|Cancellation token|

*Gets the deposit addresses for an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositsAsync</b>  

[https://docs.kucoin.com/#get-deposit-list](https://docs.kucoin.com/#get-deposit-list)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinDeposit>>> GetDepositsAsync([Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] DepositStatus? status, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter list by asset|
|`startTime`|Filter list by start time|
|`endTime`|Filter list by end time|
|`status`|Filter list by deposit status|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of deposits*  

</p>
</details>

***

<details>
<summary>
<b>GetHistoricalDepositsAsync</b>  

[https://docs.kucoin.com/#get-v1-historical-deposits-list](https://docs.kucoin.com/#get-v1-historical-deposits-list)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinHistoricalDeposit>>> GetHistoricalDepositsAsync([Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] DepositStatus? status, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter list by asset|
|`startTime`|Filter list by start time|
|`endTime`|Filter list by end time|
|`status`|Filter list by deposit status|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of historical deposits*  

</p>
</details>

***

<details>
<summary>
<b>GetHistoricalWithdrawalsAsync</b>  

[https://docs.kucoin.com/#get-v1-historical-withdrawals-list](https://docs.kucoin.com/#get-v1-historical-withdrawals-list)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinHistoricalWithdrawal>>> GetHistoricalWithdrawalsAsync([Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] WithdrawalStatus? status, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter list by asset|
|`startTime`|Filter list by start time|
|`endTime`|Filter list by end time|
|`status`|Filter list by deposit status|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of historical withdrawals*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolTradingFeesAsync</b>  

[https://docs.kucoin.com/#actual-fee-rate-of-the-trading-pair](https://docs.kucoin.com/#actual-fee-rate-of-the-trading-pair)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinTradeFee>>> GetSymbolTradingFeesAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve fees for|
|`ct`|Cancellation token|

*Get the trading fees for symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolTradingFeesAsync</b>  

[https://docs.kucoin.com/#actual-fee-rate-of-the-trading-pair](https://docs.kucoin.com/#actual-fee-rate-of-the-trading-pair)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinTradeFee>>> GetSymbolTradingFeesAsync(IEnumerable<string> symbols, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to retrieve fees for|
|`ct`|Cancellation token|

*Get the trading fees for symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetTransferableAsync</b>  

[https://docs.kucoin.com/#get-the-transferable](https://docs.kucoin.com/#get-the-transferable)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinTransferableAccount>> GetTransferableAsync(string asset, AccountType accountType, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Get the accounts for a specific asset|
|`accountType`|Filter on type of account|
|`ct`|Cancellation token|

*Gets a transferable balance of a specified account.*  

</p>
</details>

***

<details>
<summary>
<b>GetUserInfoAsync</b>  

[https://docs.kucoin.com/#get-user-info-of-all-sub-accounts](https://docs.kucoin.com/#get-user-info-of-all-sub-accounts)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KucoinSubUser>>> GetUserInfoAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of sub users*  

</p>
</details>

***

<details>
<summary>
<b>GetWithdrawalQuotasAsync</b>  

[https://docs.kucoin.com/#get-withdrawal-quotas](https://docs.kucoin.com/#get-withdrawal-quotas)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinWithdrawalQuota>> GetWithdrawalQuotasAsync(string asset, [Optional] string? network, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get the quota for|
|`network`|The network name of asset, e.g. The available value for USDT are OMNI, ERC20, TRC20, default is ERC20. This only apply for multi-chain currency, and there is no need for single chain currency.|
|`ct`|Cancellation token|

*Get the withdrawal quota for a asset*  

</p>
</details>

***

<details>
<summary>
<b>GetWithdrawalsAsync</b>  

[https://docs.kucoin.com/#get-withdrawals-list](https://docs.kucoin.com/#get-withdrawals-list)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinPaginated<KucoinWithdrawal>>> GetWithdrawalsAsync([Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] WithdrawalStatus? status, [Optional] int? currentPage, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter list by asset|
|`startTime`|Filter list by start time|
|`endTime`|Filter list by end time|
|`status`|Filter list by deposit status|
|`currentPage`|The page to retrieve|
|`pageSize`|The amount of results per page|
|`ct`|Cancellation token|

*Gets a list of withdrawals*  

</p>
</details>

***

<details>
<summary>
<b>InnerTransferAsync</b>  

[https://docs.kucoin.com/#transfer-between-master-user-and-sub-user](https://docs.kucoin.com/#transfer-between-master-user-and-sub-user)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinInnerTransfer>> InnerTransferAsync(string asset, AccountType from, AccountType to, decimal quantity, [Optional] string? clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Get the accounts for a specific asset|
|`from`|The type of the account|
|`to`|The type of the account|
|`quantity`|The quantity to transfer|
|`clientOrderId`|Client order id|
|`ct`|Cancellation token|

*Transfers assets between the accounts of a user.*  

</p>
</details>

***

<details>
<summary>
<b>WithdrawAsync</b>  

[https://docs.kucoin.com/#apply-withdraw-2](https://docs.kucoin.com/#apply-withdraw-2)  
</summary>
<p>

```C#  
Task<WebCallResult<KucoinNewWithdrawal>> WithdrawAsync(string asset, string toAddress, decimal quantity, [Optional] string? memo, bool isInner, [Optional] string? remark, [Optional] string? chain, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to withdraw|
|`toAddress`|The address to withdraw to|
|`quantity`|The quantity to withdraw|
|`memo`|The note that is left on the withdrawal address. When you withdraw from KuCoin to other platforms, you need to fill in memo(tag). If you don't fill in memo(tag), your withdrawal may not be available.|
|`isInner`|Internal withdrawal or not. Default false.|
|`remark`|Remark for the withdrawal|
|`chain`|The chain name of asset, e.g. The available value for USDT are OMNI, ERC20, TRC20, default is OMNI. This only apply for multi-chain currency, and there is no need for single chain currency.|
|`ct`|Cancellation token|

*Withdraw an asset to an address*  

</p>
</details>
