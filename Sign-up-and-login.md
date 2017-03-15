To use GameAnalytics you need a **game key** and a **game secret** for each platform you are using (iOS / Android). 

> :information_source:  
> **game key** is a unique identifier for your game.  
> **secret key** is used to protect event data from being tampered with as it travels to the GameAnalytics servers. 

Using the Xamarin Studio add-in (settings) it is possible to **sign up**/**login** and then create/retrieve these keys automatically.  

## Sign up
To sign up within Xamarin right-click on your project and choose **Options** in the context menu and scroll down to the **GameAnalytics** section. Under any of the menu item in this section you can click on the **Sign up** button to sign up.  
During this process an account will be created with a studio containing one game.  
You will be automatically logged in afterwards.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_xamarin/sign_up.png)

After you have signed up you will be asked to create a game. If your game is already published and in the app store, you can search for it using the provided app store search or you can create a new game.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_xamarin/appfigures_search.png) ![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_xamarin/add_game_appfigures.png)

## Login
To login right-click on your project and choose **Options** in the context menu and scroll down to the **GameAnalytics** section. Under any of the menu item in this section you can click on the **Login** button to open the login dialog and enter your credentials.

After succesful login under the **Setup** menu item you can select a studio and game. When a game is selected, the **game key** and **secret key** will be automatically fetched and configured.

> :information_source:  
> Once a game has been created it can take a few minutes before the GameAnalytics servers will accept events for that game.  
> You can of course always create games manually in our [tool](http://go.gameanalytics.com) and locate the keys in the game settings.

<br><br>
[**NEXT &nbsp;→**](Configure-Xamarin)