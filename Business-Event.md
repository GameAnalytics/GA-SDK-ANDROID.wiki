Business events are used to track (and validate) real-money transactions.
<br>
> :information_source:  
> Many games are hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.  

<br>
>:warning: <br>
> Some configuration is needed before receipt validation will be active.  
> Read information about validation and requirements for different platforms [here](http://www.gameanalytics.com/docs/purchase-validation). 
  
<br>
Business event with receipt
-------------------------
When submitting a Business Event supply the following from the IAP procedure.
- **receipt** (INAPP_PURCHASE_DATA)
- **signature** (INAPP_DATA_SIGNATURE)

Read more about retrieving these needed fields at the Google documentation [here](http://developer.android.com/google/play/billing/billing_reference.html).

<br>
Add a business event when an in-app purchase is completed.
``` java
GameAnalytics.addBusinessEventWithCurrency("USD", 1000, "item", "id", "cart", "[receipt]", "google_play", "[signature]");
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
store            | string  | App store used. Can only be google_play at the moment. | google_play
signature        | base64 string  | The transaction receipt signature. Null allowed. | null


<br>
If the receipt/signature is **null** (or is an invalid receipt) then it will be submitted to the GA server but will register as **not validated**. 

<br>
> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Resource Event)