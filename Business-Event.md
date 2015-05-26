Business events are used to track in-game transactions using real money.

Jailbroken devices can pollute this metric and we therefore provide **receipt validation**. Submit the receipt with the event and the GA servers will then validate the transaction. 

<!--
>:information_source: <br>
> For more information on purchase validation read [here](www.gameanalytics.com) TODO. 
-->
Business event with receipt
-------------------------
When an in-app purchase is completed you should call the following method to add a business event.
``` C#
 GA.NewBusinessEvent("USD", 999, "Weapon", "SwordOfFire", "Menu", **receipt string**, false);
```

<br>

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format. | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase. | EndOfLevel
receipt          | base64 string  | The transaction receipt. Null allowed. | null
autoFetchReceipt | boolean | Auto fetch receipt or not | false

<br>
If the receipt is **null** (or is an invalid receipt) and autoFetchReceipt=false then the GA servers will register that amount as **not validated**. 

<br>
In iOS objective-c you can get the receipt string like this (iOS7+).
```objective-c
 NSURL *receiptUrl = [[NSBundle mainBundle] appStoreReceiptURL];
 if (![[NSFileManager defaultManager] fileExistsAtPath:[receiptUrl path]]) {
     NSData *receiptData = [NSData dataWithContentsOfURL:receiptUrl];
     NSString *receipt = [receiptData base64EncodedStringWithOptions:0];
 }
```

For iOS6 you need the transaction object to get the receipt.
```objective-c
    NSData *receiptData = [transaction transactionReceipt];
    NSString *receipt = [receiptData base64Encoding];
```

Business event with auto fetch receipt (iOS7+)
-------------------------
Using an alternative method it is possible to let the SDK **retrieve the receipt automatically** when called directly after a successful in-app purchase. The code performed by the SDK is identical (almost) to the objective-c example above for iOS7+.

> :warning:  
> Using this method on **iOS6.x** devices will cause the business event to be ignored. When supporting iOS6 you should retrieve and specify receipt manually.

``` C#
 GA.NewBusinessEvent("USD", 999, "Weapon", "SwordOfFire", "Menu", null, true);
```

<br>
> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Resource Event)