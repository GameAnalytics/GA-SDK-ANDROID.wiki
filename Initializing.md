To initialize the SDK you have two options:

**1)** Since version 2.1.0 of the SDK we recommend that you call this function to initialize, using the apps main **activity**, and the **game key** and **game secret** for your game. 

``` java
// Initialize
GameAnalytics.initializeWithGameKey(activity, "[game key]", "[secret key]");
``` 

**2)** Alternatively you can use this function to initialize the SDK, using the **game key** and **game secret** for your game.

``` java
// Initialize
GameAnalytics.initializeWithGameKey("[game key]", "[secret key]");
```

Note that if you use option **2** you **MUST** call the following function inside your Activity class in the **onCreate** method, before calling any of the **configuration** functions and before calling **initializeWithGameKey** or any other GameAnalytics function:
``` java
GAPlatform.initializeWithActivity(this);
```
<br>

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
Below is a common example of the code placed in the main activity class.

``` java 
package your.package.here;

import com.gameanalytics.sdk.GameAnalytics;
import com.gameanalytics.sdk.GAPlatform;
import com.gameanalytics.sdk.StringVector;

public class MainActivity extends Activity
{
    // ... other code from your project ...

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        // ... other code from your project ...

        // Enable log
        GameAnalytics.setEnabledInfoLog(true);
        GameAnalytics.setEnabledVerboseLog(true);

        // Configure available virtual currencies and item types
        StringVector currencies = new StringVector();
        currencies.add("gems");
        currencies.add("gold");
        GameAnalytics.configureAvailableResourceCurrencies(currencies);

        StringVector itemTypes = new StringVector();
        itemTypes.add("boost");
        itemTypes.add("lives");
        GameAnalytics.configureAvailableResourceItemTypes(itemTypes);

        // Configure available custom dimensions
        StringVector customDimension01 = new StringVector();
        customDimension01.add("ninja");
        customDimension01.add("samurai");
        GameAnalytics.configureAvailableCustomDimensions01(customDimension01);

        StringVector customDimension02 = new StringVector();
        customDimension02.add("whale");
        customDimension02.add("dolphin");
        GameAnalytics.configureAvailableCustomDimensions02(customDimension02);

        StringVector customDimension03 = new StringVector();
        customDimension03.add("horde");
        customDimension03.add("alliance");
        GameAnalytics.configureAvailableCustomDimensions03(customDimension03);

        // Configure build version
        GameAnalytics.configureBuild("0.1.0");

        // Initialize
        GameAnalytics.initializeWithGameKey(this, "[game key]", "[secret key]");

        // ... other code from your project ...
    }

    // ... other code from your project ...
}
```

<br>
**User id**

The SDK will automatically generate a user id and this is perfectly fine for almost all cases. Sometimes it is useful to supply this user_id manually - for example if you download raw data for processing and need to match your internal user id (could be a database index on your user table) to the data collected through GameAnalytics. 


Note that if you introduce this into a game that is already deployed (using the automatic id) it will start counting existing users as **new users** and your metrics will be affected. Use this from the start of the app lifetime. 

``` java
 // Initialize with custom user id
 GameAnalytics.initializeWithGameKey(this, "[game key]", "[secret key]", "user1234567879");
```

<br><br>
[**NEXT &nbsp;→**](About Events)