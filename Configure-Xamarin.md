## Configure Xamarin
To access settings you need to right-click on your project, choose **Options** in the context menu and scroll down to the **GameAnalytics** section. Settings is divided into the menu items **Setup**, **Custom** and **Advanced**.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_xamarin/context_menu.png)

Once you are finished with configuring everything you can click on "Save changes" under any of the panels, this will create or update the GA_Config.cs file. When clicking 'OK' in the Options pop-up window the settings values will be saved in the GA.addin.config file under the project for saving the values for next time you open the Options window.

<br>
> :information_source:
> ANDROID GAMES: Remember to set following permissions for the application (under Android Application): AccessNetworkState, Internet, ReadExternalStorage and WriteExternalStorage

<br>
##Setup
In the Setup tab you specify the **game keys**, **secret keys** and the **build** version for each platform.  

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_xamarin/setup.png)

<br>
######Game Key + Secret Key
For each platform (iOS / Android) you need to configure a set of game keys.
> :information_source:  
> **game key** is a unique identifier for your game.  
> **secret key** is used to protect event data from being tampered with as it travels to the GameAnalytics servers. 

<br>
######Build
Build is used to specify the current version of your game. Specify it using a string.  
Recommended to use a 3 digit version like [major].[minor].[patch] 

> :information_source:  
> The build version should be used for changing **production** builds of the game.  
> We recommend creating a separate game when **implementing** or **testing** the SDK.

<br>
##Custom
Here you can configure available **custom dimensions** and **resource types**.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_xamarin/custom.png)

<br>
######Custom Dimensions
During gameplay it is possible to set values for 3 different custom dimensions. For each **custom dimension** it is needed specify a whitelist. You cannot set a **custom dimension** value unless it is specified here first.

> :information_source:  
> For more information about **custom dimensions** go [here](http://www.gameanalytics.com/docs/custom-dimensions).

<br>
######Resource Types
When submitting resource events you specify a **resource currency** and **resource item type**. It is needed to specify a whitelist for each of these. You cannot submit a resource event using other values than specified here.

<br>
##Advanced

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_xamarin/advanced.png)  

####Advanced Settings

<br>
######Submit Errors
Enable this to catch error and exception messages within Xamarin when the game is running and submit them to GameAnalytics. This is useful for discovering unforeseen issues after the game has been launched. It will submit an `error` event using the type **error**, **warning** or **critical**.  

> :information_source:  
> After a game has been launched it will only send a maximum of **10** error events automatically. Some games can generate a lot of exceptions and this cap will prevent degraded performance and unintended bandwidth usage.  

<br>
####Debug Settings
The SDK is designed to be as silent as possible and use few resources. You will therefore not get much information by default when actions or errors occur.  

<br>
######Info Log Build
The **info log** will output basic information about what is happening when your game is built for native.

<br>
######Verbose Log Build
The **verbose log** will output the event JSON data that is being sent to the GameAnalytics servers when your game is built for native.

<br><br>
[**NEXT &nbsp;→**](Using the SDK)