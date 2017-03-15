Business events are used to track in-game transactions using real money.

Jailbroken devices can pollute this metric and we therefore provide **receipt validation**. Submit the receipt with the event and the GA servers will then validate the transaction. 

<!--
>:information_source:
> For more information on purchase validation read [here](www.gameanalytics.com) TODO. 
-->
Business event with receipt
-------------------------
When an in-app purchase is completed you should call the following method to add a business event.
``` C#
 GameAnalytics.NewBusinessEvent("USD", 999, "Weapon", "SwordOfFire", "Menu", **receipt string**, false);
```

&nbsp;

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format. | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase.Max 10 unique values. | EndOfLevel
receipt          | string  | The transaction receipt. Null allowed. | null
autoFetchReceipt | boolean | Auto fetch receipt or not | false

&nbsp;
If the receipt is **null** (or is an invalid receipt) and autoFetchReceipt=false then the GA servers will register that amount as **not validated**. 

###Android receipt json schema

```
{
    "orderId": "<order_id>",
    "packageName": "<package_name>",
    "productId": "<product_id>",
    "purchaseTime": 1484080095335,
    "purchaseState": 0,
    "purchaseToken": "<purchase_token>"
}
```

This will be encoded to base64 by the GameAnalytics Android library. As a result you should pass a string similar to the json above.

Business event with auto fetch receipt (iOS7+)
-------------------------
Using an alternative method it is possible to let the SDK **retrieve the receipt automatically** when called directly after a successful in-app purchase. The code performed by the SDK is identical (almost) to the objective-c example above for iOS7+.

> :warning:  
> Using this method on **iOS6.x** devices will cause the business event to be ignored.

``` C#
 GameAnalytics.NewBusinessEvent("USD", 999, "Weapon", "SwordOfFire", "Menu", null, true);
```

&nbsp;
> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

&nbsp;&nbsp;
[**NEXT &nbsp;→**](Resource Event)