You need two parts to get the most out of the SDK for Xamarin.

- add-in (providing settings management)
- SDK library files

> :information_source:  
> Both parts can be downloaded directly from the Github repository.  
> It is recommended to get the SDK library files from the **Xamarin Component Store** to get automatic notifications when new versions of the SDK is available.

<br/>
> :warning:  
> When building for iOS the SDK only supports **iOS Unified builds**.

<br/>
## Add-in package download
Download the latest add-in package directly from the github repository.  
<br/>
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-XAMARIN/archive/master.zip)

Unzip the downloaded file and take note of the .mpack file location. To install the add-in do the following depending on what OS you are on:
- **Mac:** Xamarin Studio &#8594; Add-in Manager... &#8594; Install from file... &#8594; Select the .mpack file from where the is located
- **Windows:** Tools &#8594; Add-in Manager... &#8594; Install from file... &#8594; Select the .mpack file from where it is located

> :information_source:  
> Ignore the error message that might show up at the end of the add-in installation about failing to read the description. This is a known Xamarin bug. Just disregard it.  

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_xamarin/installation_failed.png)

<br>
## SDK library files

### Xamarin Component Store (recommended)
To install the SDK library files from the Xamarin Component Store do the following:

1. In your project right-click on the **Components** folder
2. Choose **Get more Components...**
3. In Xamarin Component Store window search for **GameAnalytics SDK**
4. Click on the newly found component
5. Click on **Add to App** to add the component to your project

> :information_source:  
> Make sure to update the installed packages to the latest version by right-clicking on the **Packages** and choose **Update**.

### Github repository
To install the SDK library files from the Github repository do the following:

- Download the .zip file from this repository [here](https://github.com/GameAnalytics/GA-SDK-XAMARIN/archive/master.zip)
- Unzip the downloaded file
- Depending on your target platform add the following files to the project's references:
  - **Android:** 
    - GameAnalytics.Android.dll
    - GameAnalytics.Android.Jar.dll
  - **iOS:**
    - GameAnalytics.iOS.dll

> :information_source:  
> For Android you must also add some additional packages. 
> Right-click on **Packages** folder, choose **Add packages...** and add the following.
> 
> Xamarin.Android.Support.v4    
> Xamarin.Android.Support.v7.AppCompat     
> Xamarin.GooglePlayServices.Ads      
> Xamarin.GooglePlayServices.Analytics      
> Xamarin.GooglePlayServices.AppIndexing      
> Xamarin.GooglePlayServices.Basement

<br/>
> :information_source:  
> Target Android version must API level 22 or higher and for iOS 8.1 or higher

<br><br>
[**NEXT &nbsp;→**](Sign up and login)