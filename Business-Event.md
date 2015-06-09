Business events are used to track (and validate) real-money transactions.
<br>
> :information_source:  
> Hacking an app will often involve faking/simulating all purchase requests and this will result in many Business events being sent to GameAnalytics for transactions that never occurred.  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This will ensure that revenue metrics reflect the actual spending in your game.

<br>
To make this work on Android this is needed.
 - add the Android **public key for licensing** in your game setting in the [tool](http://go.gameanalytics.com).
 - when submitting a Business Event supply the **receipt** and **signature** from the IAP

When a Business event is submitted the receipt, signature and app public key is used to validate the transaction on the GA servers. The result will be metrics in our tool distinguishing between valid/invalid business data.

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