Please refer to the BuzzScreen integration guide ([link](https://github.com/Buzzvil/buzzscreen-sdk-publisher/wiki/README_EN)) before proceeding with this guide.



# Launcher

Launcher starts the lockscreen and redirects to the MainActivity of publisher's application.



## 1. When the MainActivity is the app launcher

- Replace the launcher with LauncherActivity (in BuzzScreen package).

- Add meta-data in AndroidManifest with name "com.buzzvil.buzzscreen.sdk.MAIN_ACTIVITY_NAME" and original activity name as its value. In case lockscreen launches from an icon, it redirects to this.

	

- Example of AndroidManifest.xml (Before)

```xml
<meta-data
     android:name="com.buzzvil.buzzscreen.sdk.MAIN_ACTIVITY_NAME"
     android:value=".MainActivity" />
```

- Example of AndroidManifest.xml (After):

	```xml
	<?xml version="1.0" encoding="utf-8"?>
	<manifest xmlns:android="http://schemas.android.com/apk/res/android"
	          package="com.buzzvil.buzzscreen.sample">
	
	    <application
	            android:name=".App"
	            android:icon="@drawable/ic_launcher"
	            android:label="@string/app_name"
	            android:theme="@style/AppTheme">
	        <meta-data
	            android:name="com.buzzvil.buzzscreen.sdk.MAIN_ACTIVITY_NAME"
	            android:value=".MainActivity" />
	
	        <activity android:name="com.buzzvil.buzzscreen.sdk.launcher.LauncherActivity"
	            android:theme="@style/TransparentBackground"
	            android:label="@string/app_name">
	            <intent-filter>
	                <action android:name="android.intent.action.MAIN"/>
	                <category android:name="android.intent.category.LAUNCHER"/>
	            </intent-filter>
	        </activity>
	
	        <activity android:name=".MainActivity"/>
			
			......
	
	    </application>
	</manifest>
	```


	

## 2. When the app uses its own launcher activity different from MainActivity

- Remove startActivity() responsible for starting MainActivity.

	```java
	startActivity(context, MainActivity.class);
	```

- Start Buzzscreen lockscreen from an intent with MainActivity as its component.

	```java
	Intent intent = new Intent(this, MainActivity.class);
	BuzzScreen.getInstance().showLockScreen(intent);
	```

	- This starts lockscreen and redirects to MainActivity after 1s.
	- Launcher activity should have a solid background (recommended).