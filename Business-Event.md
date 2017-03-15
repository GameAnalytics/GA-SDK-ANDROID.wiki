Business events are used to track (and validate) real-money transactions.
<br>
> :information_source:  
> Many games are hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.  

&nbsp;

>:warning:   
> Some configuration is needed before receipt validation will be active.  
> Read information about validation and requirements for different platforms [here](http://www.gameanalytics.com/docs/purchase-validation). 
  

Business event with receipt
-------------------------
When submitting a Business Event supply the following from the IAP procedure.
- **receipt** (INAPP_PURCHASE_DATA)
- **signature** (INAPP_DATA_SIGNATURE)

Read more about retrieving these needed fields at the Google documentation [here](http://developer.android.com/google/play/billing/billing_reference.html).

&nbsp;

Add a business event when an in-app purchase is completed.
``` java
GameAnalytics.addBusinessEventWithCurrency("USD", 1000, "item", "id", "cart", "[receipt]", "google_play", "[signature]");
```

&nbsp;

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format. | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase. <br>Max 10 unique values. | EndOfLevel
receipt          | base64 string  | The transaction receipt. Null allowed. | null
store            | string  | App store used. Can only be google_play at the moment. | google_play
signature        | base64 string  | The transaction receipt signature. Null allowed. | null

&nbsp;

If the receipt/signature is **null** (or is an invalid receipt) then it will be submitted to the GA server but will register as **not validated**. 

### Receipt json schema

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

&nbsp;

Example: Correct receipt information
-------------------------
It is possible to use code frameworks that handle IAP flow and of course every is done a bit differently This code example uses the sample code included in Android SDK (found under **android_sdk_folder/extras/google/play_billing/samples/TrivialDrive/src/com/example/android/trivialdrivesample/util** assumes you have downloaded Google Play Billing). First of all the SkuDetails class has been modified slightly in this exampåle to expose all information needed:

&nbsp;

``` java
public class SkuDetails {
    String mItemType;
    String mSku;
    String mType;
    String mPrice;
    String mTitle;
    String mDescription;
    String mJson;
    String mCurrencyCode;
	int mPriceInCents;

    public SkuDetails(String jsonSkuDetails) throws JSONException {
        this(IabHelper.ITEM_TYPE_INAPP, jsonSkuDetails);
    }

    public SkuDetails(String itemType, String jsonSkuDetails) throws JSONException {
        mItemType = itemType;
        mJson = jsonSkuDetails;
        JSONObject o = new JSONObject(mJson);
        mSku = o.optString("productId");
        mType = o.optString("type");
        mPrice = o.optString("price");
        mTitle = o.optString("title");
        mDescription = o.optString("description");
		mCurrencyCode = o.optString("price_currency_code");
		mPriceInCents = o.optInt("price_amount_micros") / 10000;
    }

    public String getSku() { return mSku; }
    public String getType() { return mType; }
    public String getPrice() { return mPrice; }
    public String getTitle() { return mTitle; }
    public String getDescription() { return mDescription; }
	public String getCurrencyCode() { return mCurrencyCode; }
	public int getPriceInCents() { return mPriceInCents; }

    @Override
    public String toString() {
        return "SkuDetails:" + mJson;
    }
}

public void onIabPurchaseFinished(IabResult result, Purchase purchase)
{
    // Code before business event...

    SkuDetails skuDetails = currentInventory.getSkuDetails(purchase.getSku());
    GameAnalytics.addBusinessEventWithCurrency(skuDetails.getCurrencyCode(), skuDetails.getPriceInCents(), "<item_type>", purchase.getSku(), "<cart_type>", purchase.getOriginalJson(), "google_play", purchase.getSignature());

    // Code after business event...
}

// Current inventory is set after querying inventory
public void onQueryInventoryFinished(IabResult result, Inventory inventory)
{
    if (result.isFailure())
    {
        // Handle failure
    }
    else
    {
        // Other code...
        currentInventory = inventory;
    }
}
```

&nbsp;

The above example assumes you have setup **onIabPurchaseFinished** and **onQueryInventoryFinished** to called on the correct events.

#### Price (cents) and the currency ISO 4217 format
The amount is an integer with the price cent value. Also the currency has to conform to the ISO 4217 format. Make sure the price is in cents and that the currency strings are returned as required.

&nbsp;

> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

&nbsp;

[**NEXT &nbsp;→**](Resource-Event)