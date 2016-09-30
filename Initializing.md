To initialize the SDK you have two options.

###With activity
Since version **2.1.0** of the SDK we recommend that you call this function to initialize, using the apps **main activity**, and the **game key** and **game secret** for your game. 

``` java
// Initialize
GameAnalytics.initializeWithGameKey(activity, "[game key]", "[secret key]");
``` 

###Without activity calling it separately 
Alternatively you can use this function to initialize the SDK, using the **game key** and **game secret** for your game.

``` java
// Initialize
GameAnalytics.initializeWithGameKey("[game key]", "[secret key]");
```

Using this approach you **MUST** call the following function inside your Activity class in the **onCreate** method, before calling any of the **configuration** functions and before calling **initializeWithGameKey** or any other GameAnalytics function:
``` java
GAPlatform.initializeWithActivity(this);
```
<br>

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
## Session
Once initialize is called it will **start the first session** and automatically handle session changes based on activity events. Read more about sessions [here](Session Handling) including **manual session handling**.

<br>
##Example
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
        GameAnalytics.configureAvailableResourceCurrencies("gems", "gold");
        GameAnalytics.configureAvailableResourceItemTypes("boost", "lives");

        // Configure available custom dimensions
        GameAnalytics.configureAvailableCustomDimensions01("ninja", "samurai");
        GameAnalytics.configureAvailableCustomDimensions02("whale", "dolphin");
        GameAnalytics.configureAvailableCustomDimensions03("horde", "alliance");

        // Configure build version
        GameAnalytics.configureBuild("0.1.0");

        // Initialize
        GameAnalytics.initializeWithGameKey(this, "[game key]", "[secret key]");

        // ... other code from your project ...
    }

    // ... other code from your project ...
}
```

<br><br>
[**NEXT &nbsp;→**](About Events)