Call this method to initialize using the **game key** and **game secret** for your game. 

``` C#
// Initialize
GA.Initialize("[game key]", "[secret key]");
``` 

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
Below is common example of the code placed in the **AppDelegate** class.

``` objective-c  
 using GameAnalyticsSDK;

 public class AppDelegate : UIApplicationDelegate
 {
     ...

     public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
     {

         // ... other code from your project ...

         // Enable implementation log (disable in production)
         GA.SetInfoLog(true);
         GA.SetVerboseLog(false);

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

<br><br>
[**NEXT &nbsp;→**](About Events)