# Activemobile LLC Ads Android SDK

## Introduction
Here comes the introduction to Activemobile LLC and this SDK.

## Get Started
This guide is for publishers who want to monetize an Android app with Activemobile ads. A straightforward guide to integrating the ads which are relatively simpler to add.

Integrating the Activemobile Ads SDK into an app is the first step toward displaying ads and earning revenue. Once you've integrated the SDK, you can choose an ad format (such as native or rewarded video) and follow the steps to implement it.
### Adding dependencies

Add jitpack in your project-level Gradle:
```gradle
allprojects {
    repositories {
        google()
        jcenter()
        maven { url 'https://jitpack.io' }
    }
}
```

Then, add the following dependencies in your app-level Gradle:
```gradle
dependencies {
    implementation 'com.github.activemobilellc:Activemobile-ads-sdk-android:V1.0'
}
```
Synch your project after adding the above dependencies.

## Usage 
Below are instructions for different types of ads in your android apps.

### Image Banner Ads
To display an image banner, place the Banner View in the layout for the Activity or Fragment in which you'd like to display it. The easiest way to do this is to add one to the corresponding XML layout file. See example below:
```xml
<com.wizz.sdk.ImageBannerAd
        android:id="@+id/IBanner"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
```
On the java side, just initialize the View:

```Java
ImageBannerAd banner= (ImageBannerAd) findViewById(R.id.IBanner);
```
### Text Banner Ads

To display an text ad banner, place the Banner View in the layout for the Activity or Fragment in which you'd like to display it. The easiest way to do this is to add one to the corresponding XML layout file. See example below:
```xml
<com.wizz.sdk.TextAd
        android:id="@+id/TBanner"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
```
On the java side, just initialize the View:

```Java
TextAd banner= (TextAd) findViewById(R.id.TBanner);
```

### App Offer-Wall Ads

To display an App Offer-Wall ads, place the View in the layout for the Activity or Fragment in which you'd like to display it. The easiest way to do this is to add one to the corresponding XML layout file. See example below:
```xml
<com.wizz.sdk.AppWallAd
        android:id="@+id/appsBanner"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
```
On the java side, just initialize the View:

```Java
 AppWallAd ad= (AppWallAd) findViewById(R.id.appsBanner);
```

### Video Ads
To display video ads, the way to do this is to declare an object of VideoAds class and call runAds() function. See example below:

```Java
VideoAd ads= new VideoAd(MainActivity.this, getApplicationContext());
ads.runAd();
```
### Pop-up Ads
To display pop-up ads, the way to do this is to declare an object of RedirectAds class and call recieveUrl() function. See example below:

```Java
RedirectAd redirectAd= new RedirectAd(getApplicationContext());
redirectAd.recieveUrl();
```
