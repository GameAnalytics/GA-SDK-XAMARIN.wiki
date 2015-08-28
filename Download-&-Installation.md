You need two parts to get the most out of the SDK for Xamarin: The add-in and the SDK library files.

Both parts can be downloaded directly from the Github repository.

> :information_source: 
> It is recommended to get the SDK library files from the Xamarin Component Store to get automatic notifications when new versions of the SDK is available (requires NuGet Xamarin add-in installed).

## Add-in package download
Download the latest add-in package directly from our servers.
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-XAMARIN/archive/master.zip)

To install the add-in do the following depending on what OS you are on:
- **Mac:** Xamarin Studio -> Add-in Manager... -> Install from file... -> Select the file from where it is located
- **Windows:** Tools -> Add-in Manager... -> Install from file... -> Select the file from where it is located

Unzip the files and do the following.
- **GameAnalyticsSDK.Xamarin.SDK.AddIn_[version].mpack**  
  Xamarin SDK add-in package. Add the add-in: 
    - **Mac:** Xamarin Studio -> Add-in Manager... -> Install from file... -> Select the file from where it is located
    - **Windows:** Tools -> Add-in Manager... -> Install from file... -> Select the file from where it is located

- **GameAnalytics.iOS.dll**  
  Required native iOS wrapper library for GameAnalytics. Add it to your iOS project.

- **GameAnalytics.Android.dll**  
  Required native Android wrapper library for GameAnalytics. Add it to your Android project.

<br><br>
[**NEXT &nbsp;→**](Sign up and login)