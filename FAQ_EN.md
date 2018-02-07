# FAQ

* [General FAQ](FAQ_EN#general-faq)
  * [Device resources](FAQ_EN#device-resources)
    * [We have concern about the battery consumption issue.](FAQ_EN#we-have-concern-about-the-battery-consumption-issue)
    * [How much more data will users spend with BuzzScreen?](FAQ_EN#how-much-more-data-will-users-spend-with-buzzscreen)
  * [Privacy policy](FAQ_EN#privacy-policy)
    * [Should I ask user's approval for using personally identifiable data?](FAQ_EN#should-i-ask-users-approval-for-using-personally-identifiable-data)
    * [Is it mandatory to send user's gender and age?](FAQ_EN#is-it-mandatory-to-send-users-gender-and-age)
    * [What kind of information do you collect from the SDK and how long do you keep this information?](FAQ_EN#what-kind-of-information-do-you-collect-from-the-sdk-and-how-long-do-you-keep-this-information)
  * [Test](FAQ_EN#test)
    * [Can you provide sample apps?](FAQ_EN#can-you-provide-sample-apps)
    * [Can I get an account to access the dashboard?](FAQ_EN#can-i-get-an-account-to-access-the-dashboard)
    * [How can I check the test ads and contents?](FAQ_EN#how-can-i-check-the-test-ads-and-contents)
    * [Can I register my own creatives and use them for the test?](FAQ_EN#can-i-register-my-own-creatives-and-use-them-for-the-test)
* [SDK integration](FAQ_EN#sdk-integration)
  * [Integration](FAQ_EN#integration)
    * [Can I know the size of the SDK?](FAQ_EN#can-i-know-the-size-of-the-sdk)
    * [How long does it take and how much resources do we need for integration?](FAQ_EN#how-long-does-it-take-and-how-much-resources-do-we-need-for-integration)
    * [Is it possible to change the SDK so that it can be serviced from API Level 14?](FAQ_EN#is-it-possible-to-change-the-sdk-so-that-it-can-be-serviced-from-api-level-14)
  * [Design](FAQ_EN#design)
    * [Can you support custom feature development?](FAQ_EN#can-you-support-custom-feature-development)
    * [Can we modify the slider of the lockscreen?](#can-we-modify-the-slider-of-the-lockscreen)
    * [Is it ok to proceed with the GUI guide reference resolution of 1080px * 1920px?](FAQ_EN#is-it-ok-to-proceed-with-the-gui-guide-reference-resolution-of-1080px--1920px)
    * [Is there any specific icon standard for upper left button, lower right button in the screen area?](FAQ_EN#is-there-any-specific-icon-standard-for-upper-left-button-lower-right-button-in-the-screen-area)
    * [Can the area where the pop-up appears when the upper left button is clicked, the area that appears when users swipe the right button to the left, and time / date area be freely defined in the safe area?](FAQ_EN#can-the-area-where-the-pop-up-appears-when-the-upper-left-button-is-clicked-the-area-that-appears-when-users-swipe-the-right-button-to-the-left-and-time--date-area-be-freely-defined-in-the-safe-area)
    * [Is there an interaction platform for view / unlock content buttons? Is it unnecessary to define GUI separately?](FAQ_EN#is-there-an-interaction-platform-for-view--unlock-content-buttons-is-it-unnecessary-to-define-gui-separately)
* [Server / DB](FAQ_EN#server--db)
  * [DB](FAQ_EN#db)
    * [What is the field size definition for table design?](FAQ_EN#what-is-the-field-size-definition-for-table-design)
  * [Network](FAQ_EN#network)
    * [How much increase of server traffic should I expect?](FAQ_EN#how-much-increase-of-server-traffic-should-i-expect)
    * [If it fails to not load contents and ads on the lockscreen, which screen will the users see?](FAQ_EN#if-it-fails-to-not-load-contents-and-ads-on-the-lockscreen-which-screen-will-the-users-see)
    * [Does the lockscreen work without problem when users are abroad(data roaming)?](FAQ_EN#does-the-lockscreen-work-without-problem-when-users-are-abroaddata-roaming)
  * [Postback / Request](FAQ_EN#postback--request)
    * [How often does the point request come?](FAQ_EN#how-often-does-the-point-request-come)
    * [When is it possible for the media company to know that reward accumulation was successful?](FAQ_EN#when-is-it-possible-for-the-media-company-to-know-that-reward-accumulation-was-successful)
    * [What happens if users fails to get a reward due to poor network connection?](FAQ_EN#what-happens-if-users-fails-to-get-a-reward-due-to-poor-network-connection)
  * [Security](FAQ_EN#security)
    * [How can I find out whether SSL certificate is applied?](FAQ_EN#how-can-i-find-out-whether-ssl-certificate-is-applied)
    * [How do you manage your security level?](FAQ_EN#how-do-you-manage-your-security-level)
    * [Give me a list of Whitelist IP for callback integration.](FAQ_EN#give-me-a-list-of-whitelist-ip-for-callback-integration)

## General FAQ

### Device resources

#### We have concern about the battery consumption issue.
> We have several years of experience in Lockscreen SDK optimization. Battery consumption is optimized and we already passed a strict secreening process of the major Korean companies. By test run on Galaxy S6 in 2016:
- When unlocked 100 times a day, BuzzScreen consumes 0.28% (7mAh - when the maximum capacity of battery is 2,500mAh) more than using the default Android System Lockscreen
- When unlocked 100 times a day, BuzzScreen consumes 2.4% (62mAh - when the maximum capacity of battery is 2,500mAh) more than not using any lockscreen.

### How much more data will users spend with BuzzScreen?
> - Avg : 0.6MB/day
- Max : 12MB/day - only in case when users see the lockscreen 60 times a day
- one image : 100KB
- BuzzScreen caches up to the first and second images and cache when users scroll.

### Privacy policy

#### Should I ask user's approval for using personally identifiable data?
> We DO NOT collect "personally identifiable information (e.g, phone number, e-mail address, etc.)" of users. We collect (non-identifiable) data such as ...
- Google Advertising ID 
- Android ID
- Device Language (e.g, English, Japanese)
- Device Manufacturer
- Device Model
- Telecom Operator
- Operating System / Operating System Version
- User Agent
- Gender (if any)
- Age (if any)
- Locale Information (if any)
- Application Installed (if any)
- etc.

#### Is it mandatory to send user's gender and age?
> Yes, it is required for targeting. 

#### What kind of information do you collect from the SDK and how long do you keep this information?
> GAID and encrypted Android device information will be used to measure ad performance and to prevent abusing. Developers should pass 'user ID' for reward payment and 'gender and age' information for targeting. Please refer to the [Privacy Policy and Terms of Use of Buzzvil](https://www.buzzvil.com/privacy-policy-2/) for detailed information.

### Test

#### Can you provide sample apps?
> Download the 'Sample Project' in our [GitHub](https://github.com/Buzzvil/buzzscreen-sdk-publisher). Once you build the app with the project, you can check a sample implementation. 

#### Can I get an account to access the dashboard?
> Please ask your account manager with your email address to receive login credentials. 

#### How can I check the test ads and contents?
> You can see the list of contents and ads at the Buzzscreen dashboard.

#### Can I register my own creatives and use them for the test?
> You can register your test creatives at the Buzzscreen dashboard and also check the list of contents and ads that we already registered. The creatives you set will be immediately visible on the lockscreen.

## SDK integration

### Integration

#### Can I know the size of the SDK?
> 1mb

#### How long does it take and how much resources do we need for integration?
> It depends on developer's resource allocation. In general, SDK & API integration takes about one month. You can expect an average of one to two months including two weeks of test period. If you add custom feature development, it might take more time. You can complete all the task within a week in case you are in a hurry. The resources required for the integration depends on your custom specification. If you proceed to a minimum, with a few lines of code, one developer can complete the integration in 3 days. On the other hand, if you add various custom features, you might need more time and resources. It takes an average of one to two months to complete the integration. 

#### Is it possible to change the SDK so that it can be serviced from API Level 14?
> 15 is recommended, but 14 is also okay to go. Exclude mediation-facebook from build gradle (app level) and override target app's AndroidManifest.xml like below.
```
// exclude
compile ('com.buzzvil:buzzscreen:1.+') {
    exclude group: 'com.buzzvil.buzzscreen.ext', module: 'mediation-facebook'
}
// override
<uses-sdk tools:overrideLibrary="
com.buzzvil.buzzscreen.sdk,
com.buzzvil.buzzscreen.sdk.mp,
com.buzzvil.locker.mediation.appnext,
com.buzzvil.locker.mediation.baidu,
com.buzzvil.buzzscreen.sdk.migration,
com.buzzvil.exoplayer2,
com.buzzvil.buzzscreen.sdk.bridge" />
```

### Design

#### Can you support custom feature development?
> Possible, but not recommended. Please consult with the account manager.

#### Can we modify the slider of the lockscreen? 
> You can control the following components inside the slider:
```
<com.buzzvil.buzzscreen.sdk.widget.Slider
     android:id=“@+id/locker_slider”
     android:layout_width=“match_parent”
     android:layout_height=“wrap_content”
     android:layout_alignParentBottom=“true”
     android:layout_centerHorizontal=“true”
     android:layout_marginBottom=“8dp”
     slider:sl_left_icon=“@drawable/locker_landing”
     slider:sl_pointer=“@drawable/locker_slider_normal”
     slider:sl_pointer_drag=“@drawable/locker_slider_drag”
     slider:sl_radius=“128dp”
     slider:sl_right_icon=“@drawable/locker_unlock”
     slider:sl_text_size=“14sp” />
```

#### Is it ok to proceed with the GUI guide reference resolution of 1080px * 1920px? 
> Please make it based on the ratio of 1080 * 1920. And also design the actual values according to the % by resolution and dpi.

#### Is there any specific icon standard for upper left button, lower right button in the screen area?
> No. You can freely design a scalable design that fits various Android screens.

#### Can the area where the pop-up appears when the upper left button is clicked, the area that appears when users swipe the right button to the left, and time / date area be freely defined in the safe area?
> Yes, you can change the layout as desired. However, since the safe area is the part where the advertisement should come out well, please design it so as not to cover the advertisement as much as possible.

#### Is there an interaction platform for view / unlock content buttons? Is it unnecessary to define GUI separately?
> You can either create it yourself or use a widget that we provide. If you use our widget, you can customize the icons.

## Server / DB

### DB

#### What is the field size definition for table design?
> Please refer to [postback integration guide's 4. HTTP Request Parameters](https://github.com/Buzzvil/buzzscreen-sdk-publisher/wiki/POSTBACK_EN#4-http-request-parameters).

### Network

#### How much increase of server traffic should I expect?
> It depends on your reward payment cycle. According to the reward frequency settings, the number of request might range from three to nine times of DAU.  

#### If it fails to not load contents and ads on the lockscreen, which screen will the users see?
> The preset default page will be displayed. You can set the default image during the integration process. Please contact your account Manager for samples of default images.

#### Does the lockscreen work without problem when users are abroad(data roaming)?
> Lockscreen works without any problem. However, it is recommended to temporarily turn off the lockscreen because there may be unwanted data consumption.

### Postback / Request

#### How often does the point request come?
> The amount of daily point accumulation request depends on the base reward cycle. If the cycle is 1.5 hour, the request is average DAU * 9. If the cycle is 2.5 hours, it is DAU * 5.

#### When is it possible for the media company to know that reward accumulation was successful?
> When a request from the BuzzScreen server to the media server receives a 200 response. If not 200, we try again.

#### What happens if users fails to get a reward due to poor network connection?
> If the reward is not received, our server will retry maximum five times exponentially within 24 hours. (1 min, 10 min, 1 hour, 3 hour, 24 hour)

### Security

#### How can I find out whether SSL certificate is applied? 
> If it is http, it is not applied. If it is https, it is applied.

#### How do you manage your security level? 
> It is secured with https. We also provides AES encryption, if necessary.

#### Give me a list of Whitelist IP for callback integration.
> Please contact the Account Manager.

