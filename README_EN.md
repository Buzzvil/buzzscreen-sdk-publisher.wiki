# BuzzScreen SDK for Android

- Buzzvil's library for integrating BuzzScreen with Android lockscreen apps.
- **Note: Due to the change of google policy, lockscreen app should only perform lock screen function.** Publishers who have already integrated BuzzScreen SDK inside their media app should refer to [Migration Guide](https://github.com/Buzzvil/buzzscreen-sdk-publisher-migration/wiki/README-EN).
- **Note: Following GDPR(General Data Protection Regulation), Buzzvil has implemented additional functions for user consent and updated privacy policy.** For publishers who have EU users where GDPR applies, please refer to [GDPR Guide](GDPR) for integration modification. 
- Requires Android version 4.0.3 (API level 15) or newer.
- Below are the key values necessary for the integration:
  - `app_key` : Please find the `app_key` on your BuzzScreen dashboard. Please ask your account manager if the account details are not provided yet. ([Required in the `BuzzScreen.init` method](#1-initialization--call-init-and-launch))
  - `app_license` : Please ask your account manager. ([Required in the `AndroidManifest.xml` setting](#add-the-following-codes-to-androidmanifestxml))
- It is required to submit the integrated APK file to your account manager for review before going live.

## Integration guide - simple version

Our simplest integration method – add BuzzScreen to your Android application in just a few easy steps.

The reference sample : **sample/basic**

> Please refer to the sample included in the SDK before applying to your app.

### Prerequisites

The following API server should be prepared for the service of lockscreen application.

- Login API: Media API server for login to lockscreen app
- Reward API: Media API server that will actually process the request and provide rewards for the user. For more information, please refer to [reward accumulation section](#3-reward-accumulation-via-postback---server-to-server-integration).

### 1. Add Libraries

#### Add the following codes to `build.gradle` in your app module.

> **Caution** Starting from BuzzScreen SDK 1.8.9.0, repositories url and the name/route of mediation dependency have been changed. Please refer below.

```Gradle
repositories {
    //maven { url "https://dl.bintray.com/buzzvil/buzzscreen/" } // BuzzScreen SDK 1.8.5.1 and below
    maven { url "https://dl.bintray.com/buzzvil/maven/" } // BuzzScreen SDK 1.8.9.0 and above
    maven { url "http://dl.appnext.com/" }
}

...

dependencies {
    implementation 'com.buzzvil:buzzscreen:1.9.8.0'

    implementation 'com.google.android.gms:play-services-base:16.0.1'
    implementation 'com.google.android.gms:play-services-ads:15.0.1'
    implementation 'com.google.android.gms:play-services-location:16.0.0'

    //optional: please add codes below for Mobvista integration 
    //implementation 'com.buzzvil.buzzscreen.ext:mediation-mobvista:8.11.2.0' //BuzzScreen SDK 1.8.5.1 version
    //implementation 'com.buzzvil.mediation:sdk-mobvista:8.11.2.0' // Between BuzzScreen SDK 1.8.9.0 and the version below 1.9.0.7
    //implementation 'com.buzzvil.mediation:sdk-mobvista:9.0.2.0' //BuzzScren SDK 1.9.0.7 and above

    // Global publishers should also add the following line. This only works with Buzzscreen SDK version higher than 1.7.0
    implementation 'com.buzzvil.mediation:sdk-outbrain:2.5.3.1'
}
```

> Google Play announced a [policy](https://android-developers.googleblog.com/2017/12/improving-app-security-and-performance.html) requiring new apps and app updates set `targetSdkVersion` to 26. The policy goes into effect in August 2018 for new apps and November of the same year for app updates.<br>
> In response to the policy, we updated `compileSdkVersion` as 26 & `buildToolsVersion` as 26.0.2 in buzzscreen sdk higher than 1.7.1 . Therefore,<br><br>
> i) Your app should be updated to `compileSdkVersion` 26 & `buildToolsVersion` 26.0.2 in order to use buzzscreen version same or higher than 1.7.1<br>
> ii) If the two updates above are impossible for your app, please set buzzscreen version to 1.7.0 or lower.<br>
> **Note** : With the gradle plugin version 3.x.x or higher, you do not need to specify `buildToolsVersion`.

> Please set the versions of `com.google.android.gms:play-services-base`, `com.google.android.gms:play-services-ads` and `com.google.android.gms:play-services-location` to match the version number of Google Play Services in your app.
> Otherwise you might get compile errors such as `com.android.dex.DexException`. If you encounter any errors, please do not hesitate to contact your account manager.

> If support library version 26 is used the following is necessary:<br>
>
> i) Upgrade play service version to 12 or higher(recommend latest 15.0.1 version) due to the instability of GCM(Google Cloud Messaging).<br>
>
> ii) `com.android.support:appcompat-v7` version should be 26.0.2 or higher.
>
>

#### Add the following codes to `AndroidManifest.xml`.

```Xml
<manifest>
    <application>
        ...
        <!-- Configuration for BuzzScreen-->
        <!-- app_license meta-data is unnecessary for BuzzScreen SDK version 1.9.5.6 or higher -->
        <meta-data
            android:name="app_license"
            android:value="<app_license>" />
        
        <!-- plist meta-data is unnecessary for BuzzScreen SDK version 1.9.0.7 or higher -->
        <meta-data
            android:name="com.buzzvil.locker.mediation.baidu.plist"
            android:value="<plist>" />

        <!--optional: for Mobvista integration, codes below need to be added (BuzzScreen SDK 1.8.5.1 and above)
                      But, if you use BuzzScreen SDK 1.9.3.0 and above, codes related to 'app_id' is not necessary -->
        <meta-data
            android:name="com.buzzvil.locker.mediation.mobvista.app_id"
            android:value="<app_id>" />

        <meta-data
            android:name="com.buzzvil.locker.mediation.mobvista.app_key"
            android:value="<app_key>" />
    </application>
</manifest>
```

> Please ask your account manager for `<app_license>`. But, app_license meta-data is unnecessary for BuzzScreen SDK version 1.9.5.6 or higher
> * For partners integrating Mobvista, `<app_key>` needs to be added. Please contact BD managers to get the app key.
### 2. Call Methods

In order to integrate BuzzScreen into Android apps, please follow the 3 steps below:
	**1) Initialization -> 2) Set User Profile -> 3) Turn on/off the Lock Screen**

#### 1) Initialization : call init() and launch()

- `BuzzScreen.init()` : Place this code in the onCreate() in your application class. You MUST call this method prior to any other method calls of the Buzzscreen SDK. Please see the required parameters below.

  - String appKey : `app_key`. Please find the `app_key` on your BuzzScreen dashboard. 

  - Context context : The application context (you can simply use `this`)

  - Class<?> lockerActivityClass : A Lock screen activity class. You can simply use `SimpleLockerActivity.class` which is already provided in the SDK. You can also implement your own lock screen activity class to suit unique needs of yours, by subclassing `BaseLockerActivity.class`. Please refer to 'Lock Screen Customization' on [BuzzScreen SDK Advanced Integration](ADVANCED-USAGE_EN)

  - int imageResourceIdOnFail : An image file to be displayed when either network error occurs or there is no campaign available temporarily. Include the file as resource inside the app. Use the resource id of the image.

    > **Note** : If it is the first time to create application class in your app, please do not forget to register application class in AndroidManifest.xml

```Java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        ...
        // app_key : `app_key` for SDK usage. Find it on your BuzzScreen dashboard.
        // SimpleLockerActivity.class : Lock screen activity class
        // R.drawable.image_on_fail : An image file to be displayed when either network error occurs or there is no campaign available temporarily
        BuzzScreen.init("app_key", this, SimpleLockerActivity.class, R.drawable.image_on_fail);
    }
}
```

- `BuzzScreen.getInstance().launch()` : Call this method in the very first activity of your app.

#### 2) Set User Profile

- `UserProfile` : You can set user profile information in this Class. You must call `setUserId(String userId)` in order for the SDK to behave correctly. `userId` is a unique value by which publishers can identify each user. This value will be passed back to your server in a postback when there's a reward accumulation event. Ad campaigns will be targeted to specific demo by using information set by `setBirthYear` and `setGender` methods.

- You can get `UserProfile` by calling `BuzzScreen.getInstance().getUserProfile()`.

##### A list of set methods in UserProfile Class (**Required**)

- `setUserId(String userId)` : Set user ID 
- `setBirthYear(int birthYear)` : Set age by Year of Birth of the user in 4 digits (e.g, 1988)
- `setGender(String gender)` : Set gender by using predefined string constants below: 
  - `UserProfile.USER_GENDER_MALE` : For male
  - `UserProfile.USER_GENDER_FEMALE` : For female

> **Note** : If you do not set targeting information, ads with targeted will not be allocated to lockscreen, which will reduce the total number of ads users can see. Please refer to [BuzzScreen Custom Targeting](CUSTOM_TARGETING_EN) for more information.

- `setRegion(String region)` : Set region (optional, talk to your account manager for more info.)

> Keep in mind that you must set userId before calling `BuzzScreen.getInstance().activate()`

#### 3) Turn on/off the Lock Screen

- `BuzzScreen.getInstance().activate()` : Turn on BuzzScreen. 

  - `activate()` doesn't need to be called repeatedly unless `deactivate()` is called. BuzzScreen will be kept activated once activate() is called and lock screen cycle will be managed automatically since then. 

  - If un-removable ongoing notification is created at Notification area after calling this method, please refer to [Lock Screen Service Notification](LOCKSCREEN-SERVICE-NOTIFICATION_EN). The guide shows you how to make use of the notification.

  - You can get a callback when the lock screen is ready. Implement and provide the following interface and pass it as the parameter for the activate() method as `BuzzScreen.getInstance().activate(ActivateListener listener)`
    ​    

    ```Java
    public interface ActivateListener {
        void onReady();// This will be called when the first lockscreen is ready to be shown.
    }
    ```

- `BuzzScreen.getInstance().deactivate()` : Turn off BuzzScreen.

  - `BuzzScreen.getInstance().logout()` : Call this when the user has loggeed-out. This method calls `deactivate()`, and removes all the UserProfile related info from the device.

- `BuzzScreen.getInstance().setSettings(BuzzScreen.Settings.FINISH_IN_SEC, set_seconds)` (v. 1.9.2.3 or higher): Set time (in seconds) for which BuzzScreen disappears when there is no user activity. This method is called after `BuzzScreen.init`.

  - Default: 60 seconds
  - `BuzzScreen.getInstance().setSettings(BuzzScreen.Settings.FINISH_IN_SEC, 30)`: 30 seconds
  - `BuzzScreen.getInstance().setSettings(BuzzScreen.Settings.FINISH_IN_SEC, 0)`: Turns off this feature, i.e. BuzzScreen will not dissapear

### 3. Reward Accumulation (via Postback) - Server to Server Integration

- When a reward accumulation event occurs from a user, BuzzScreen does not handle this in the client side. Instead the BuzzScreen server will make a reward accumulation request to the publisher's server and the publisher's server should process the request and provide rewards for the user.
- Regarding implementing the postback, please refer to [BuzzScreen's Postback API guidelines](POSTBACK_EN).

> If you would like to send the user a push notification on point accumulation, it should be processed/sent from your server after receiving a reward accumulation request from BuzzScreen.

#### Point accumulation request flow:

![Task Flow](postback_flow.png)

### 4. Additional Features

- If you need any of the following features, please refer to [BuzzScreen SDK Integration Guideline - Advanced](ADVANCED-USAGE_EN):
  - Customized lock screen, slider UI, clock UI, or extra lock screen widgets.
  - Separating the lock screen process from main process for efficient memory usage.
- To enable customized targeting features, please refer to ["BuzzScreen Custom Targeting"](CUSTOM_TARGETING_EN).
- To customize lockscreen service notification, please refer to [Locksceen Service Notification Guideline](LOCKSCREEN-SERVICE-NOTIFICATION_EN).

### Disabling Battery Optimization
With Android 9, the lockscreen app functionality may be limited due to the battery optimization. Our battery optimization alert feature can guide users to opt out the application from battery optimiation.

#### Applying battery optimization aleart feature
- Call the method shown below in the `onCreate()` of your main activity
- `showBatteryGuideIfNeeded(Activity mainActivity, View view)`: Sets the activity and view for the alert message
    - `mainActivity`: Activity that will be showing the alert message
    - `view`: Content view

> A Snackbar will be shown if the activity's theme is AppCompat. Otherwise, a dialog will appear and the view parameter will not be used. 

**Sample code**

```Java
public class MainActivity extends Activity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
    ...
    BuzzScreen.getInstance().showBatteryGuideIfNeeded(this, findViewById(android.R.id.content));
    ...
    }
}
```