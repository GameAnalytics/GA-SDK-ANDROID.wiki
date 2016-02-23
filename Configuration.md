The **configuration phase** happens **before initialization** is called. The available configuration options are listed here.
- build
- available (allowed) custom dimensions
- available (allowed) resource currencies
- available (allowed) resource item types

<br>
**Build**

Build is used to specify the current version of your game. Specify it using a string. Recommended to use a 3 digit version like [major].[minor].[patch] 
``` java
 // Set build version
 GameAnalytics.configureBuild("android 1.0.0");
```

<br>
**User id**

The SDK will automatically generate a user id and this is perfectly fine for almost all cases. Sometimes it is useful to supply this user_id manually - for example if you download raw data for processing and need to match your internal user id (could be a database index on your user table) to the data collected through GameAnalytics. 


Note that if you introduce this into a game that is already deployed (using the automatic id) it will start counting existing users as **new users** and your metrics will be affected. Use this from the start of the app lifetime. 

``` java
 GameAnalytics.configureUserId("user1234567879");
```
<br>
**Specifying allowed values**

For certain types it is required to define a whitelist containing possible unique values during the configuration phase. When the SDK is being used (after initialization) **only the specified values** will be allowed. **20** values are allowed for each list.

<br>
> :information_source: <br>
> Processing many unique dimension values can be taxing for our servers. A few games with a poor implementation can seriously increase our cost and affect stability. Games will be blocked if they submit too many unique dimension values. We have this configuration requirement to guide users into planning what dimension values can be used.

<br>
``` java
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
```
<br><br>
[**NEXT &nbsp;→**](Initializing)