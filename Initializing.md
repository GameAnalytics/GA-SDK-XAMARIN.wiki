Call this method to initialize using the **game key** and **game secret** for your game. 

``` C#
// Initialize
GameAnalytics.Initialize("[game key]", "[secret key]");
``` 

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
Below is common example of the code placed in the **AppDelegate** class. This is the manual way of doing it.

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
         GA.SetBuild("0.1.0");

         // Set available virtual currencies and item types
         GA.SetAvailableResourceCurrencies("gems", "gold");
         GA.SetAvailableResourceItemTypes("boost", "lives");

         // Set available custom dimensions
         GA.SetAvailableCustomDimensions01("ninja", "samurai");
         GA.SetAvailableCustomDimensions02("whale", "dolphin");
         GA.SetAvailableCustomDimensions03("horde", "alliance");

         // Initialize
         GA.Initialize("[game key]", "[secret key]");

         return true;
     }

     ...
 }
```

And here is how to use the saved values from the Xamarin SDK add-in.

``` C#
 using GameAnalyticsSDK;

 public class AppDelegate : UIApplicationDelegate
 {
     ...

     public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
     {

         // ... other code from your project ...

         // Initialize from json
         GA.InitializeFromJson(GA_Config.Json);

         return true;
     }

     ...
 }
```
<br><br>
[**NEXT &nbsp;→**](About Events)