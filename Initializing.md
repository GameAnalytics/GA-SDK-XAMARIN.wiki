Call this method to initialize using the **game key** and **game secret** for your game. 

``` C#
// Initialize
GameAnalytics.Initialize("[game key]", "[secret key]");
``` 

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
Below is common example for Android and iOS. This is the manual way of doing it.

iOS:
``` C#
 using GameAnalyticsSDK;

 public class AppDelegate : UIApplicationDelegate
 {
     ...

     public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
     {

         // ... other code from your project ...

         // Enable implementation log (disable in production)
         GameAnalytics.SetInfoLog(true);
         GameAnalytics.SetVerboseLog(false);

         // Set build version
         GameAnalytics.SetBuild("0.1.0");

         // Set available virtual currencies and item types
         GameAnalytics.SetAvailableResourceCurrencies("gems", "gold");
         GameAnalytics.SetAvailableResourceItemTypes("boost", "lives");

         // Set available custom dimensions
         GameAnalytics.SetAvailableCustomDimensions01("ninja", "samurai");
         GameAnalytics.SetAvailableCustomDimensions02("whale", "dolphin");
         GameAnalytics.SetAvailableCustomDimensions03("horde", "alliance");

         // Initialize
         GameAnalytics.Initialize("[game key]", "[secret key]");

         return true;
     }

     ...
 }
```

Android:
``` C#
 using GameAnalyticsSDK;

 public class MainActivity : Activity
 {
     ...

     protected override void OnCreate (Bundle bundle)
     {

         // ... other code from your project ...

         // Enable implementation log (disable in production)
         GameAnalytics.SetInfoLog(true);
         GameAnalytics.SetVerboseLog(false);

         // Set build version
         GameAnalytics.SetBuild("0.1.0");

         // Set available virtual currencies and item types
         GameAnalytics.SetAvailableResourceCurrencies("gems", "gold");
         GameAnalytics.SetAvailableResourceItemTypes("boost", "lives");

         // Set available custom dimensions
         GameAnalytics.SetAvailableCustomDimensions01("ninja", "samurai");
         GameAnalytics.SetAvailableCustomDimensions02("whale", "dolphin");
         GameAnalytics.SetAvailableCustomDimensions03("horde", "alliance");

         // Initialize
         GAPlatform.InitializeWithActivity(this);
         GameAnalytics.Initialize("[game key]", "[secret key]");

         return true;
     }

     ...
 }
```
And here is how to use the saved values from the Xamarin SDK add-in.

iOS:
``` C#
 using GameAnalyticsSDK;

 public class AppDelegate : UIApplicationDelegate
 {
     ...

     public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
     {

         // ... other code from your project ...

         // Initialize from json
         GameAnalytics.InitializeFromJson(GA_Config.Json);

         return true;
     }

     ...
 }
```

Android:
``` C#
 using GameAnalyticsSDK;

 public class MainActivity : Activity
 {
     ...

     protected override void OnCreate (Bundle bundle)
     {

         // ... other code from your project ...

         // Initialize from json
         GAPlatform.InitializeWithActivity(this);
         GameAnalytics.InitializeFromJson(GA_Config.Json);
     }

     ...
 }
```
<br><br>
[**NEXT &nbsp;→**](About Events)