The **configuration phase** happens **before initialization** is called. The available configuration options are listed here.
- build
- available (allowed) custom dimensions
- available (allowed) resource currencies
- available (allowed) resource item types

&nbsp;
**Build**

Build is used to specify the current version of your game. Specify it using a string. Recommended to use a 3 digit version like [major].[minor].[patch] 
``` C#
 // Set build version
 GameAnalytics.SetBuild("alpha 0.1.0");
```

&nbsp;
**User id**

The SDK will automatically generate a user id and this is perfectly fine for almost all cases. Sometimes it is useful to supply this user_id manually - for example if you download raw data for processing and need to match your internal user id (could be a database index on your user table) to the data collected through GameAnalytics. 


Note that if you introduce this into a game that is already deployed (using the automatic id) it will start counting existing users as **new users** and your metrics will be affected. Use this from the start of the app lifetime. 

``` C#
 GameAnalytics.SetCustomId("user1234567879");
```

&nbsp;
**Specifying allowed values**

For certain types it is required to define a whitelist containing possible unique values during the configuration phase. When the SDK is being used (after initialization) **only the specified values** will be allowed. **20** values are allowed for each list.

&nbsp;
> :information_source: <br>
> Processing many unique dimension values can be taxing on our servers. A few games with a poor implementation can seriously increase our cost and stability. We will block games that submit too many unique dimension values. Therefore we have this requirement in the SDK to guide users into planning their dimension values.

&nbsp;
``` C#
 GameAnalytics.SetAvailableResourceCurrencies("gems", "gold");
 GameAnalytics.SetAvailableResourceItemTypes("boost", "lives");

 // Set available custom dimensions
 GameAnalytics.SetAvailableCustomDimensions01("ninja", "samurai");
 GameAnalytics.SetAvailableCustomDimensions02("whale", "dolphin");
 GameAnalytics.SetAvailableCustomDimensions03("horde", "alliance");
```
&nbsp;
>:information_source:  
> Each **resource currency** string should only contain [A-Za-z] characters.  

<!--
**Engine Version**

If you use an engine framework (like [Cocos2d](http://cocos2d.org/)) then it is possible to specify this here.
``` objective-c
 // Set engine version
 [GameAnalytics configureEngineVersion:@"cocos2d 2.2.6"];
```
-->
&nbsp;
[**NEXT &nbsp;→**](Initializing)