# Feed Integration Guide for BuzzScreen

Feed 를 연동할 경우, 기존의 Campaign rolling 기능이 아닌, 스와이프 업을 통해 진입할 수 있는 Feed 기능을 제공합니다.

- module 내 `build.gradle` 의 `dependencies` 에 Feed SDK 추가
    - Android Support library 25 이상을 사용해야 합니다.
```groovy
compile 'com.buzzvil.buzzscreen.ext:feed-sdk:2.0.1.0'
```

- Feed 설정 켜기 : `BuzzScreen.init()` 호출 이후 `BuzzScreen.getInstance().setUseFeed(true)` 메소드를 호출하여 Feed 기능을 켤 수 있습니다. Feed사용시에는 `BaseLockerActivity`가 아닌 `BaseLockserSlidingActivity`를 상속받은 잠금화면 액티비티 클래스를 사용해야합니다. 커스터마이징을 하지 않는 경우 SDK내에서 제공하는 `SimpleLockerSlidingActivity.class`를 설정합니다. 커스터마이징을 하는 경우 직접 구현한 잠금화면 액티비티 클래스를 설정합니다. 자세한 사항은 [잠금화면 커스터마이징 가이드](FEED_v2#잠금화면-커스터마이징-가이드---전체-화면-슬라이딩-버전) 설명을 참조하세요.

```java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        ...
        // app_key : SDK 사용을 위한 앱키로, 어드민에서 확인 가능
        // SimpleLockerSlidingActivity.class : Feed와 함께 사용되는 잠금화면 액티비티 클래스
        // R.drawable.image_on_fail : 네트워크 에러 혹은 일시적으로 잠금화면에 보여줄 캠페인이 없을 경우 보여주게 되는 이미지.
        BuzzScreen.init("app_key", this, SimpleLockerSlidingActivity.class, R.drawable.image_on_fail);
        BuzzScreen.getInstance().setUseFeed(true);
    }
}
```

# 잠금화면 커스터마이징 가이드 - 전체 화면 슬라이딩 버전

락스크린 액티비티가 기존의 `BaseLockerActivity` 가 아닌, `BaseLockerSlidingActivity` 를 상속 받도록 할 경우 특정 Slider 뷰에서 뿐만 아니라 화면 전체에서 unlock, landing 을 위한 터치 이벤트를 처리할 수 있습니다.

> BaseLockerSlidingActivity 를 구현한 샘플은 SDK 내 `SimpleLockerSlidingActivity` 를 참고하세요.

## 레이아웃
레이아웃에는 필수적으로 **시계, 슬라이더**가 포함되어 있어야 합니다. 

- 시계 : 레이아웃에 뷰를 추가하고, 해당 뷰에 표시되는 값은 액티비티 내의 `onTimeUpdated`에서 처리합니다.
- 슬라이더 : 아래의 구성 요소들을 변경할 수 있습니다.

### Customizable attributes in Slider
```xml
<declare-styleable name="Slider_v2">
<!--General-->
<attr name="sl_margin_bottom" format="dimension"/>
<!--Left-->
<attr name="sl_left_icon"/>
<attr name="sl_left_sub_icon" format="reference"/>
<attr name="sl_left_text_color" format="color|reference"/>
<attr name="sl_left_text_size" format="dimension"/>
<!--Right-->
<attr name="sl_right_sub_icon" format="reference"/>
<attr name="sl_right_background" format="reference"/>
<attr name="sl_right_text_color" format="color|reference"/>
<attr name="sl_right_text_size" format="dimension"/>
</declare-styleable>
```

![Slider Sample](slider_sample.png)

|슬라이더 속성|설명|
|--------|--------|
|slider:sl_margin_bottom|슬라이더 양쪽 뷰의 화면 하단으로부터의 거리|
|slider:sl_left_icon|슬라이더 왼쪽 가운데 아이콘|
|slider:sl_left_sub_icon|슬라이더 왼쪽 가장자리 아이콘|
|slider:sl_left_text_color|슬라이더 왼쪽 텍스트 색상|
|slider:sl_left_text_size|슬라이더 왼쪽 텍스트의 크기|
|slider:sl_right_sub_icon|슬라이더 오른쪽 가장자리 아이콘|
|slider:sl_right_background|슬라이더 오른쪽 배경|
|slider:sl_right_text_color|슬라이더 오른쪽 텍스트 색상|
|slider:sl_right_text_size|슬라이더 오른쪽 텍스트의 크기|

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
오른쪽 슬라이더의 텍스트는 캠페인 타입에 따라 바뀔 수 있습니다. getCallToAction() 호출을 통해서 캠페인에 들어갈 텍스트를 구해옵니다. 만약 받아온 텍스트가 없다면 기본값인 bs_default_cta를 사용하거나 기관이 원하는 문구를 넣도록 합니다.

### updateCallToAction(String callToAction) 
이 함수는 오른쪽 슬라이더의 포인트 값과 getCallToAction() 호출을 통해서 받아온 텍스트를 결합 시킵니다.

```Java
protected void onCurrentCampaignUpdated(Campaign campaign) {
// 좌우 포인트가 변경되었을 때 UI 업데이트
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
## 액티비티 클래스

전체 화면 슬라이더를 잠금화면에 연동하기 위해서는 다음과 같은 작업이 필요합니다.

- 슬라이더 생성 : 슬라이더 attribute 를 커스터마이징 해서 쓰려면 Slider 를 inflate 한 뒤, onCreate() 에서 `setSlider(Slider slider)` 를 호출해 등록해야 합니다. 커스터마이징 없이 기본 디자인의 슬라이더(`SliderDefaultStyle` 참조)를 쓸 경우, `getSlider()` 호출을 통해 Slider 객체를 얻을 수 있습니다.

- 슬라이더 Swipe 리스너 등록 : `setOnSwipeListener(Slider.OnSwipeListener listener)` 을 통해 오른쪽으로 밀었을때 잠금해제가 되고, 왼쪽으로 밀었을때 랜딩이 되도록 리스너를 등록합니다.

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

- 좌/우 포인트 업데이트 : 첫화면에 노출되는 각각의 캠페인에 따라 화면에 표시되는 좌/우 포인트 변경이 필요합니다. 캠페인이 변할 때마다 BaseLockerSlidingActivity 내의 함수인 onCurrentCampaignUpdated 가 호출되므로 이를 오버라이딩하여 이 함수의 파라미터로 전달되는 campaign 정보를 이용해 Slider.setLeftText와 Slider.setRightText를 통해 포인트 정보를 업데이트 해야 합니다.
