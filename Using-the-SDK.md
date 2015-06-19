Now we should be ready for adding code to activate the SDK! 

1. configuration
2. initialization
3. adding events or changing dimensions

The **configuration** and **initialization** steps should be called inside the **onCreate** method of the Activity (e.g. MainActivity.java) class which is created first in the app. Also need to add the following piece of code somewhere inside the Activity class in the **onCreate** method:

``` java
static
{
    System.loadLibrary("GameAnalytics");
}
```

<br>
Once step 1 & 2 is done you can add events at different parts of the game code where some relevant action is happening.

<br>
Remember to import the GameAnalytics package whenever you need to call the SDK.
``` java
import com.gameanalytics.sdk.*;
```

<br>
Before calling the **configuration** and **initialization** you need to call this inside your Activity class:
``` java
GAPlatform.initializeWithContext(this.getApplicationContext());
```

<br><br>
[**NEXT &nbsp;→**](Configuration)