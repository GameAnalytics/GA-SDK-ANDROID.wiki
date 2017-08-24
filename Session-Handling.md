By default the SDK will handle session start/end **automatically**, but it is also possible to **manually control** this yourself.

&nbsp;

> :warning: 
> <br>Be aware that the initialization will **always** automatically start the first session even with manual session handling. **If you are using ads** in your game there is a big possibility that the onPause() and onStop() events will be triggered when the ads are showing which will interfere with the session length for information on how to fix this to look [here](https://github.com/GameAnalytics/GA-SDK-ANDROID/wiki/Session-Handling#handling-ads-and-preserve-correct-session-length)

&nbsp;

## Automatic session handling
The automatic session handling will track the focused time the user is spending in your game - from game launch to the user leaving the game.

#### session start
On Android a new session will start **once the game is launched** or when the app is **resuming** if there is no current session.

#### session end
A session will end **once the game is going to homescreen** (or is not visible anymore).

It will end the session at once if the application received the **onStop** event from the **game activity**. It can also end the session if **onPause** event was received and 90 seconds have passed (sometimes only the **onPause** will trigger even though the user left the app).

## Manual session handling
The automatic session handling only works if the game is contained in **one activity**.  

It will then handle session end and start based on the events on that single activity. This behavior is common (having one activity) but some games define multiple activities and this automatic session handling will not work in an optimal way.  

If your game does have multiple activities (or you just want to be in control when to start and end sessions) you can enable/disable manual session handling by calling this at any given time:

``` java 
GameAnalytics.setEnabledManualSessionHandling(true);
```

You will then need to call **endSession** and **startSession** at the appropriate times.  

> :warning: 
> <br>With manual session handling it is recommended to also call **endSession** when the game activity event **onStop** is fired. This will ensure a correct session close when users click the home or on/off button.  


&nbsp;

### endSession()  

``` java 
GameAnalytics.endSession();
```

This will end a session if:
- manual session handling is enabled
- a session **is active**
- SDK is initialized (initialize will start a session automatically)

&nbsp;

### startSession()  

``` java 
GameAnalytics.startSession();
```

This will start a new session if:
- manual session handling is enabled
- SDK is initialized (initialize will start a session automatically)

If a current session is active then it will **end the current session and start a new one**.  

### Handling ads and preserve correct session length
Ads will most likely trigger onPause() and onStop() which will interfere with the session length of the game. To prevent this you need to use manual session handling at least when you are about to show ads. Here is an example using AdColony but it should easily apply to ad SDKs with the own events surrounding the ad (on showing and on finished ad):

``` java
@Override
public void onAdColonyAdAttemptFinished(AdColonyAd ad)
{
    GameAnalytics.setEnabledManualSessionHandling(true);
}

@Override
public void onAdColonyAdAttemptFinished(AdColonyAd ad)
{
    GameAnalytics.setEnabledManualSessionHandling(false);
}
```

If you are already using manual session handling from the beginning of your game then you don't need to worry about this.

&nbsp;

## Behind the scenes
This is what happens when the session is starting or ending.  

#### Session start
 1. Generate new session.
 2. Add a session start event (a "user" event).
 3. Start the periodic activation of submitting queued events.
 4. Next event submit will fix potential missing session_end from earlier sessions.

#### Session end
 1. Stop the periodic activation of submitting queued events.
 2. Add a session_end event.
 3. Submit queued events.

&nbsp;

[**NEXT &nbsp;→**](Event-Queue)
