# Optional : ADN Integration Guide

This guide is only for publishers who have discussed with our account manager on opting in additional ad network mediation library prior to BuzzScreen SDK integration.

## 1. MoPub

Please follow the instructions below to opt in MoPub mediation library to BuzzScreen SDK.

- MoPub can only be opted in for **BuzzScreen SDK 1.7.0.0 or higher**.

### Add the following lines of code to `build.gradle`.

```Gradle
repositories {
    //maven { url "https://dl.bintray.com/buzzvil/buzzscreen/" } //For BuzzScreen SDK version 1.8.5.1 or below
    maven { url "https://dl.bintray.com/buzzvil/maven/" } //For BuzzScreen SDK version 1.8.9.0 or higher
    
}

...

dependencies {
    //implementation 'com.buzzvil.buzzscreen.ext:mediation-mopub:5.00.0.1'//For BuzzScreen SDK version 1.8.5.1 or below
    implementation 'com.buzzvil.mediation:sdk-mopub:5.3.0.0' //For BuzzScreen SDK version 1.8.9.0 or higher
}

```

### Add the following lines of code to `AndroidManifest.xml`.

Replace `<unit_id>` of `android:value` provided by your account manager. 

> **Note** : Do not modify the value of `android:name`.

```Xml
<manifest>
    <application>
        ...
        <meta-data
            android:name="com.buzzvil.locker.mediation.mopub.ad_unit_id"
            android:value="<unit_id>" />
        ...
    </application>
</manifest>
```

**If the application's API level is 14:**

> We recommend API level 15 or higher for BuzzScreen SDK. However, if you not to change the API level, you may refer to [FAQ](https://github.com/Buzzvil/buzzscreen-sdk-publisher/wiki/FAQ_EN) and override the MoPub library on `AndroidManifest.xml`.

<br>

## 2. AdMob

Please follow the instructions below to opt in AdMob mediation library to BuzzScreen SDK.

- AdMob can only be opted in for **BuzzScreen SDK 1.9.3.0 or higher**.

### Add the following lines of code to `build.gradle`.

```Gradle
repositories {
    maven { url "https://dl.bintray.com/buzzvil/maven/" }
}

...

dependencies {
    implementation "com.buzzvil.mediation:sdk-admob:17.1.1.0"
}
```

> **Note** : Make sure to set `com.google.android.gms:play-services-ads` library version as 17.1.1.

### Add the following lines of code to `AndroidManifest.xml`.

Replace `<app_id>` of `android:value` provided by your account manager. 

> **Note** : Do not modify the value of `android:name`.

```Xml
<manifest>
    <application>
        ...
        <meta-data
            android:name="com.google.android.gms.ads.APPLICATION_ID"
            android:value="<app_id>" />
        ...
    </application>
</manifest>
```