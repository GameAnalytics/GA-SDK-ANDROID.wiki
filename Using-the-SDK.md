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
> :warning:  
> If your game/application supports devices with API level lower than 14 **you need to add this code to your application** inside your Activity class, as registering callbacks for pausing/resuming/stopping the application cannot be done automatically. This will affect for example session lengths.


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

##Manual session handling
The GameAnalytics SDK assumes your game is contained in one activity and start a new session once you initialize it and it will end the session once the application received the onStop event from the "game activity" (or after 90 seconds after receiving the onPause event if the onResume event been triggered before). A new session will be started when receiving the onResume event if there is current session. If your game doesn't fit this behaviour, for example your game spans over several activities or you just want to be in control when to start and end sessions, you can enable (or disable) manual session handling by calling this ar any given time:

``` java 
GameAnalytics.setEnabledManualSessionHandling(true);
```

<br>
###endSession()
To end the current session, call this:

``` java 
GameAnalytics.endSession();
```

This will end a session if:
- manual session handling is enabled
- a session **is active**
- SDK is initialized (initialize will start a session automatically)

It will send a required **session_end** event automatically and then stop the event queue submitting events.

<br>
###startSession()
To start a new session, call this:

``` java 
GameAnalytics.startSession();
```

This will start a new session if:
- manual session handling is enabled
- a session **not active** after calling endSession()
- SDK is initialized (initialize will start a session automatically)

It will generate a new session and start the event queue submitting events.

<br>
> :warning: 
> <br>Remember you still need to initialize the SDK which automatically start the first session.

<br><br>
[**NEXT &nbsp;→**](Configuration)