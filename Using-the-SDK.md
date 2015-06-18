Now we should be ready for adding code to activate the SDK! 

1. configuration
2. initialization
3. adding events or changing dimensions

The **configuration** and **initialization** steps should be called inside the **onCreate** method of Activity (e.g. MainActivity.java) class which is created first in the app. Also need to add the following piece of code somewhere inside the Activity class:

``` c#
static
{
    System.loadLibrary("GameAnalytics");
}
```

<br>
Once step 1 & 2 is done you can add events at different parts of the game code where some relevant action is happening.

<br>
Remember to import header BLA BLA.
``` objective-c
 #import "GameAnalytics.h"
```

<br><br>
[**NEXT &nbsp;→**](Configuration)
