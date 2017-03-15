During the game it is possible to set information about your users that will then be annotated to all other events.

* gender
* Facebook ID
* birthyear (age)

> :information_source:<br>
> These user values will persist cross session/game-launch.
> Set them to nil to reset.


Set gender.
``` C#
 GameAnalytics.SetGender(GAGender.Female);
```

Set birthyear.
``` C#
 GameAnalytics.SetBirthYear(1980);
```

Set Facebook ID.
``` C#
 GameAnalytics.SetFacebookId("123456789012345");
```



Field        | Type     | Description | Example 
:------------| :------- | :------------- | :---------
gender       | string   | Gender of player. | GAGender.Female,  GAGender.Male
birthYear    | string   | The year the player was born. | 1980
facebookId   | string   | Facebook Id of the player. | 123456789012345

<!--

> :information_source:  
> Read more about user information [here](www.gameanalytics.com)
-->

  
[**NEXT &nbsp;→**](Debugging)