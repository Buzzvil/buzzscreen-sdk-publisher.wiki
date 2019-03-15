# Feed Integration Guide for BuzzScreen

Feed provides a function that shows news feed which can be entered through swipe-up. Publishers can choose to use either the feed function or the existing campaign rolling function. 

- Add Feed SDK to `dependencies` in `build.gradle` in module
    - Need to use Android Support library version 25 or higher. 
```groovy
compile 'com.buzzvil.buzzscreen.ext:feed-sdk:2.0.1.0'
```


- Turn on Feed Settings : Use `BuzzScreen.getInstance().setUseFeed(true)` method after the `BuzzScreen.init ()` to turn on the feed function. When using Feed, publishers must use lockscreen activity class that inherits from `BaseLockserSlidingActivity` not `BaseLockerActivity`. If publishers do not want to make any customization, set `SimpleLockerSlidingActivity.class` that SDK provides. In case of customizaion, set self-implemented lockscreen activity class. For more information, please refer to [Lockscreen Customizing Guide](FEED_v2#잠금화면-커스터마이징-가이드---전체-화면-슬라이딩-버전).

```java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        ...
        // app_key : App key for using BuzzScreen SDK, can be checked in Admin
        // SimpleLockerSlidingActivity.class : Default lockscreen activity class used with Feed
        // R.drawable.image_on_fail : An Image to be shown when there is no campagign to show temporarily or when network error occurs. 
        BuzzScreen.init("app_key", this, SimpleLockerSlidingActivity.class, R.drawable.image_on_fail);
        BuzzScreen.getInstance().setUseFeed(true);
    }
}
```

# Lockscreen Customizing Guide - Full-screen Sliding Version 

If a lockscreen activity inherits the `BaseLockerSlidingActivity` rather than the existing `BaseLockerActivity`, publisher can handle touch events for unlock and landing on the full screen as well as in a Slider view.

> For a sample implemented BaseLockerSlidingActivity, please refer to `SimpleLockerSlidingActivity` in the SDK.

## Layout
The layout must include **Clock, Slider**. 

- Clock : Add a view to the layout. The value displayed in that view is handled by `onTimeUpdated` in the activity. 
- Slider : The following components can be modified.

### Customizable attributes in Slider
```xml
<declare-styleable name="Slider_v2">
  <!--General-->
  <attr name="sl_margin_bottom" format="dimension"/>
  <!--Left-->
  <attr name="sl_left_icon" format="reference"/>
  <attr name="sl_left_sub_icon" format="reference"/>
  <attr name="sl_left_background" format="reference"/>
  <attr name="sl_left_text_color" format="color|reference"/>
  <!--Right-->
  <attr name="sl_right_icon" format="reference"/>
  <attr name="sl_right_sub_icon" format="reference"/>
  <attr name="sl_right_background" format="reference"/>
  <attr name="sl_right_text_color" format="color|reference"/>
  <!--Both Side-->
  <attr name="sl_side_text_size" format="dimension"/>
  <!--Center-->
  <attr name="sl_center_icon" format="reference"/>
  <attr name="sl_center_text_size" format="dimension"/>
  <attr name="sl_center_view_margin_bottom" format="dimension"/>
</declare-styleable>
```

![Slider Sample](slider_sample.png)

|Slider Property|Explanation|
|--------|--------|
|slider:sl_margin_bottom|Distance from the bottom of the screen to both slider views|
|slider:sl_left_icon|Slider icon in left center|
|slider:sl_left_sub_icon|Slider icon in the edge of left slider|
|slider:sl_left_text_color|Text color of left slider|
|slider:sl_left_text_size|Size of left slider|
|slider:sl_right_sub_icon|Slider icon in the edge of right slider|
|slider:sl_right_background|Background of right slider|
|slider:sl_right_text_color|Text color of right slider|
|slider:sl_right_text_size|Size of right slider|

### cf. Slider Default Style (Used in SimpleLockerSlidingActivity)
```xml
<style name="SliderDefaultStyle">
<!--General-->
<item name="sl_margin_bottom">20dp</item>
<!--Left-->
<item name="sl_left_icon">@drawable/ic_unlock</item>
<item name="sl_left_sub_icon">@drawable/ic_arrow_right</item>
<item name="sl_left_text_color">@android:color/white</item>
<item name="sl_left_text_size">12sp</item>
<!--Right-->
<item name="sl_right_sub_icon">@drawable/ic_arrow_left</item>
<item name="sl_right_background">@drawable/bg_landing</item>
<item name="sl_right_text_color">@android:color/black</item>
<item name="sl_right_text_size">16sp</item>
</style>
```
### getCallToAction()
The text of the right slider can change depending on a campaign type. You can get the text by calling this function. If there are no texts returned, please use bs_default_cta as a default value or other text you want.

### updateCallToAction(String callToAction) 
This function enables to merge current point of the right slider and the text returned from getCallToAction() into one string.

```Java
protected void onCurrentCampaignUpdated(Campaign campaign) {
// UI updates when point amount changes on left/right slider
int landingPoints = campaign.getLandingPoints();
int unlockPoints = campaign.getUnlockPoints();

if (landingPoints > 0) {
slider.setRightText(String.format("+%d", landingPoints));
} else {
slider.setRightText("");
}

if (unlockPoints > 0) {
slider.setLeftText(String.format("+%d", unlockPoints));
} else {
slider.setLeftText("");
}
String callToAction = campaign.getCallToAction();
if (TextUtils.isEmpty(callToAction)) {
callToAction = getResources().getString(R.string.bs_default_cta);
}
slider.updateCallToAction(callToAction);
}
```
## Activity Class 

In order to integrate full-screen slider to the lockscreen, the following steps are necessary.

- Slider Creation : To customize the slider attribute, publisher needs to register Slider object by calling `setSlider(Slider slider)` from onCreate() after inflating the Slider. If publisher uses the default slider design(see `SliderDefaultStyle`) without any customization, publisher can get the Slider object by calling `getSlider()`

- Slider Swipe Listener Registration : Register listener to make it unlocked when swiped to the right and landed when swiped to left through `setOnSwipeListener(Slider.OnSwipeListener listener)`. 

```java
slider.setOnSwipeListener(new Slider.OnSwipeListener() {
    @Override
    public void onLeft() {
        landing();
    }

    @Override
    public void onRight() {
        unlock();
    }
});
```

- Point UI Update : When a campaign is shown on the first screen, it is necessary to change the point displayed on the screen(left/right) according to each campaign. As onCurrentCampaignUpdated function in BaseLockerSlidingActivity is called whenever the campaign changes, publisher needs to override it and update point information 
using campaign information passed through this function's parameter through Slider.setLeftText and lider.setRightText. 
