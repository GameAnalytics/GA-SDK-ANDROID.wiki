Now we should be ready for adding code to activate the SDK! 

1. configuration
2. initialization
3. adding events or changing dimensions

The **configuration** and **initialization** steps should be called inside the **onCreate** method of the Activity (e.g. MainActivity.java) class which is created first in the app. 

<br>
Once step 1 & 2 is done you can add events at different parts of the game code where some relevant action is happening.

<br>
Remember to import the GameAnalytics package whenever you need to call the SDK.
``` java
import com.gameanalytics.sdk.*;
```

<br>
Before calling the **configuration** and **initialization** you need to call this inside your Activity class in the **onCreate** method:
``` java
GAPlatform.initializeWithActivity(this);
```

<br>
> :warning:
> If your game/application supports devices with API level lower than 14 you need to add this code to your application inside your Activity class, as registering callbacks for pausing, resuming and stopping the application cannot be done autamically then and will affect the precision of the session lengths:

``` java
@Override
protected void onResume()
{
	super.onResume();
	// Only needed if your API level is below 14.
	if (Build.VERSION.SDK_INT < Build.VERSION_CODES.ICE_CREAM_SANDWICH) {
		GAPlatform.onActivityResumed(this);
	}
}

@Override
protected void onPause()
{
	super.onPause();
	// Only needed if your API level is below 14.
	if (Build.VERSION.SDK_INT < Build.VERSION_CODES.ICE_CREAM_SANDWICH) {
		GAPlatform.onActivityPaused(this);
	}
}

@Override
protected void onStop()
{
	super.onStop();
	// Only needed if your API level is below 14.
	if (Build.VERSION.SDK_INT < Build.VERSION_CODES.ICE_CREAM_SANDWICH) {
		GAPlatform.onActivityStopped(this);
	}
}
```

<br><br>
[**NEXT &nbsp;→**](Configuration)