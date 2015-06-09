Business events are used to track (and validate) real-money transactions.
<br>
> :information_source:  
> Many games are hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.  

<br>
To make this work on Android you need the following.
 - Add the Android **public key for licensing** in your game setting in the [tool](http://go.gameanalytics.com).
 - When submitting a Business Event supply the **receipt** (INAPP_PURCHASE_DATA) and **signature** (INAPP_DATA_SIGNATURE) from the IAP process

Read more about these fields at the Google documentation [here](http://developer.android.com/google/play/billing/billing_reference.html).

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
If the receipt/signature is **nil** (or is an invalid receipt) then it will be submitted to the GA server but will register as **not validated**. 

<br>
> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Resource Event)