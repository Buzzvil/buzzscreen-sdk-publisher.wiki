# General Data Protection Regulation

* The General Data Protection Regulation(GDPR) is a regulation in EU law on data protection and privacy for all individuals within European Union and the European Economic Area. 
* To comply with GDPR, Buzzvil provides additional methods to obtain/manage user consent. The BuzzScreen privacy policy has also been updated accordingly. Publishers with EU traffic **MUST** implement these methods. Only EU users will be affected by these changes. 
* Children under age 16 are unable to activate lockscreen as Buzzvil will not collect user data of them to comply with GDPR. 


## Basic User Flow
### 1. Consent Dialog 
* Under GDPR, explicit user consent is required for lawful personal data processing.
* When `activateIfConsent()` is called, the consent dialog will be displayed on the activity where this method is called. 

![Consent Dialog](consent_dialog.png)
		
			
### 2. Revoke Dialog 
* Under GDPR, users have right to revoke their consent for data processing at any time.
* Appears when `showRevokeConsentDialog()` is called. 

![Revoke Dialog](revoke_dialog.png)


## The Methods That Need to be Modified (Mandatory)
Due to GDPR, the following two methods from the existing BuzzScreen SDK should be changed. 

### 1. Initialization
* `BuzzScreen.init()`

	A parameter(PrivacyPolicy) is added to the existing. All parameters including this method are as follows: 

	- `String appKey` : Please find the `app_key` on your BuzzScreen dashboard. 

	- `Context context` : The application context (you can simply use `this`)

	- `Class<?> lockerActivityClass` : A Lock screen activity class. You can simply use `SimpleLockerActivity.class` which is already provided in the SDK. You can also implement your own lockscreen activity class to suit unique needs of yours, by subclassing `BaseLockerActivity.class`. Please refer to 'Lock Screen Customization' on [BuzzScreen SDK Advanced Integration](ADVANCED-USAGE_EN)

	- `int imageResourceIdOnFail` : An image file to be displayed when either network error occurs or there is no campaign available temporarily. Include the file as resource inside the app. Use the resource id of the image.

    - `PrivacyPolicy privacyPolicy` : Parameter to be used by the publisher that must receive user consent due to GDPR. For publishers who have EU users where GDPR applies, please use `PrivacyPolicy.GDPR`. 

**Example**
```java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        ...
        // app_key : `app_key` for SDK usage. Find it on your BuzzScreen dashboard.
        // SimpleLockerActivity.class : Lock screen activity class
        // R.drawable.image_on_fail : An image file to be displayed when either network error occurs or there is no campaign available temporarily
        // PrivacyPolicy.GDPR : this parameter indicates that the publisher needs to get GDPR consent from users
        BuzzScreen.init("app_key", this, SimpleLockerActivity.class, R.drawable.image_on_fail, PrivacyPolicy.GDPR);
    }
}
```

### 2. Lockscreen Activation
* `BuzzScreen.getInstance().activateIfConsent(Activity activity, OnActivateListener listener)` 

	Use this method instead of `BuzzScreen.getinstance().activate()`. Following 2 parameters are required. 

	**Parameters**
    - `Activity activity` : Pass the current activity.
    - `OnActivateListener`
        - `onActivated()` : This method will be called when the lockscreen is activated. 
    	- `onCancelledByUser()` : This method will be called when a user cancels the consent dialog.
    	- `onNetworkError()` : This method will be called when a network error occurs.

**Example**
```java
BuzzScreen.getInstance().activateIfConsent(MainActivity.this, new BuzzScreen.OnActivateListener() {
        @Override
        // When the lockscreen is activated
        public void onActivated() {
            showActivatedToast();
        }

        // When the dialog is closed by the user	
        @Override
        public void onCancelledByUser() {
            showCancelledToast();
        }

        // When network error occurs
        @Override
        public void onNetworkError() {
            showNetworkErrorToast();
        }
    });
```

## The Methods That Need to be Added (Mandatory)

* `BuzzScreen.getInstance().showRevokeConsentDialog(Activity activity, OnConsentRevokeListener listener)`

	Use this method to show a revoke dialog. It is useful when you implement your own BuzzScreen opt-out switch/button.

	**Parameters**
    - `Activity activity` : Pass current activity. 
    - `OnConsentRevokeListner`
    	- `onConsentRevoked()` : This method will be called when a user revokes consent.
    	- `onCancelledByUser()` : This method will be called when a user closes the revoke dialog by pressing the cancel button.

* `BuzzScreen.getInstance().isConsentGranted()`

	Use this method to check consent status of a user. This method returns `True` if the user has already consented, and `False` if not. It is useful when you want to manage the state of a BuzzScreen opt-out switch/button.

**Example**

```java
if(! BuzzScreen.getInstance().isConsentGranted()){
	BuzzScreen.getInstance().showRevokeConsentDialog(MainActivity.this, new BuzzScreen.OnConsentRevokeListener() {
            @Override
            //when consent is revoked by user
            public void onConsentRevoked() {
                showRevokedToast();
            }

            @Override
            //when revoke dialog is closed by user
            public void onCancelledByUser() {
                showCancelledToast();
            }
	    });	
}else{
	doNotShowDialog();
}
```

## How to Use Sample App
1. Set `boolean useGDPR` to `true` in `Constants.java`
```java
public class Constants {
    public static final boolean useGDPR = true;
}
```
2. Build `Sample App`
3. Before running the app, make sure you change the IP address to that of any EU country













