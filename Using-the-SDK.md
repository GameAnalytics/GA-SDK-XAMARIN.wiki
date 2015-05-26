Now we should be ready for adding code to activate the SDK! 

1. configuration
2. initialization
3. adding events or changing dimensions

The **configuration** and **initialization** steps should be called inside the common iOS method **applicationDidFinishLaunchingWithOptions** located in the **AppDelegate** class.

<br>
The **configuration** and **initialization** steps can be done manually or by using the values saved in GA_Config using the Xamarin SDK add-in like so which will set all configurations and call initialize:

``` C#
 GA.InitializeFromJson(GA_Config.Json);
```

<br>
Once step 1 & 2 is done you can add events at different parts of the game code where some relevant action is happening.

<br>
Remember to add the GameAnalyticsSDK namespace whenever you need to call the SDK.
``` C#
 using GameAnalytisSDK;
```

<br><br>
[**NEXT &nbsp;→**](Configuration)
