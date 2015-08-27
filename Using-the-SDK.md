Now we should be ready for adding code to activate the SDK! 

1. configuration
2. initialization
3. adding events or changing dimensions

The **configuration** and **initialization** steps should be called inside the **FinishedLaunching** located in the **AppDelegate** class for iOS class and inside ** OnCreate** located in the **MainActivity** class for Android.

<br>
On **Android** before doing any configuration of initialization you should initialize with application context like this:
``` C#
 GAPlatform.InitializeWithContext(Application.Context);
```

<br>
The **configuration** and **initialization** steps can be done manually or by using the values saved in GA_Config using the Xamarin SDK add-in like so which will set all configurations and call initialize:

``` C#
 GameAnalytics.InitializeFromJson(GA_Config.Json);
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