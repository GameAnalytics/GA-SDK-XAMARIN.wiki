>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

Below is an example on how to use the saved values from the Xamarin SDK add-in.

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
         GameAnalytics.Initialize(this, GA_Config.Json);
     }

     ...
 }
```
<br><br>
[**NEXT &nbsp;→**](About Events)