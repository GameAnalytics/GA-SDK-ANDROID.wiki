Business events are used to track (and validate) real-money transactions.

Jailbroken devices can pollute revenue data as they will often fake all purchase requests and thus amounts in Business events sent to GameAnalytics will not reflect correct revenue.
Therefore we provide **receipt validation** verifying each purchase after it has been submitted.

For Android Business events it is needed to send the receipt and the receipt-signature.
It is also needed to configure the **TODO** app public key in our tool.

When a Business event is submitted the GA servers will use the receipt, signature and app public key to verify. In the tool you will be able to distinguish between valid/invalid business data.

<!--
>:information_source: <br>
> For more information on purchase validation read [here](www.gameanalytics.com) TODO. 
-->
Business event with receipt
-------------------------
When an in-app purchase is completed you should call the following method to add a business event.
``` java
// TODO [GameAnalytics addBusinessEventWithCurrency:@"USD" amount:999 itemType:@"Weapon" itemId:@"SwordOfFire" cartType:@"Menu" receipt:**receipt string**];
```

<br>

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format. | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase. | EndOfLevel
receipt          | base64 string  | The transaction receipt. Nil allowed. | nil
signature        | base64 string  | The transaction receipt signature. Nil allowed. | nil


<br>
If the receipt is **nil** (or is an invalid receipt) then the GA servers will register that amount as **not validated**. 

<br>
In iOS objective-c you can get the receipt string like this (iOS7+).
```java
 NSURL *receiptUrl = [[NSBundle mainBundle] appStoreReceiptURL];
 if (![[NSFileManager defaultManager] fileExistsAtPath:[receiptUrl path]]) {
     NSData *receiptData = [NSData dataWithContentsOfURL:receiptUrl];
     NSString *receipt = [receiptData base64EncodedStringWithOptions:0];
 }
```

<br>
> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Resource Event)