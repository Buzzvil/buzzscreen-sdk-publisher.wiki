# 버즈스크린 SDK 연동 가이드 - 고급
["버즈스크린 SDK 연동 가이드 - 기본"](https://github.com/Buzzvil/buzzscreen-sdk-publisher/wiki#버즈스크린-sdk-연동-가이드---기본)을 먼저 진행한 후에 필요에 따라 본 문서 내용을 진행하세요.
- [잠금화면 커스터마이징](#잠금화면-커스터마이징) : 시계 및 하단 슬라이더 UI 변경, 위젯 추가
- [프로세스 분리](#프로세스-분리) : 메모리의 효율적 사용을 위해 프로세스 분리 지원
- [추가 기능](#추가-기능) : 간단한 기능 모음

## 잠금화면 커스터마이징
참고 샘플 : **sample/custom**
> 반드시 샘플을 확인하고 실제 자신의 코드에 적용바랍니다.

잠금화면은 하나의 액티비티로 구성되며, 일반적인 액티비티와 마찬가지로 레이아웃을 만들어주고, 액티비티 클래스 내에서 몇 가지 필수 함수들을 호출 혹은 구현해주면 됩니다.

### 레이아웃
레이아웃에는 필수적으로 **시계, 슬라이더**가 포함되어 있어야 하며, 캠페인 이미지에 따라 뷰들의 가독성이 떨어지지 않게 하기 위해 배경 그라데이션을 추가하는 것이 좋습니다. 그 외에 커스텀화 된 기능을 위한 뷰(아래 그림의 카메라 shortcut 등)를 추가할 수 있습니다.
>참고:[레이아웃 가이드라인](https://drive.google.com/file/d/0B1aKRQxB-KLJZlpHbjdNaFBBTms/view?usp=sharing)

![Layout](layout.jpg)

- 시계 : 레이아웃에 뷰를 추가하고, 해당 뷰에 표시되는 값은 액티비티 내의 `onTimeUpdated`에서 처리합니다.
- 슬라이더 : 슬라이더를 구성하는 모든 이미지들을 변경할 수 있습니다.

    |슬라이더 속성|설명|
    |--------|--------|
    |slider:sl_left_icon|슬라이더의 왼쪽 아이콘|
    |slider:sl_right_icon|슬라이더의 오른쪽 아이콘|
    |slider:sl_pointer|슬라이더의 가운데 이미지|
    |slider:sl_pointer_drag|슬라이더의 가운데 눌렀을 때 이미지|
    |slider:sl_radius|슬라이더 중심과 좌우 아이콘 중심까지의 반지름|
    |slider:sl_text_size|슬라이더의 포인트 텍스트의 크기(Default : 14sp)|
    
    슬라이더 속성 사용 예제
	```Xml
    <com.buzzvil.buzzscreen.sdk.widget.Slider
        android:id="@+id/locker_slider"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="8dp"
        slider:sl_left_icon="@drawable/locker_landing"
        slider:sl_pointer="@drawable/locker_slider_normal"
        slider:sl_pointer_drag="@drawable/locker_slider_drag"
        slider:sl_radius="128dp"
        slider:sl_right_icon="@drawable/locker_unlock"
        slider:sl_text_size="14sp" />
    ```

- 배경 그라데이션 : 현재 보여지는 캠페인 이미지에 따라 시계 및 슬라이더의 가독성이 떨어질 수 있으므로 해당 UI 뒤에 배경 그라데이션을 넣어줍니다.
- 뷰 추가 : 일반적인 뷰와 같이, 원하는 뷰를 레이아웃에 배치하고, 기능은 액티비티 내에서 구현합니다.
> 주의사항: 시계, 버튼 등의 컴포넌트의 사이즈를 sp로 설정할 경우 유저의 폰트 크기 설정에 따라 잠금화면 레이아웃이 바뀔 수 있습니다. 따라서 sp 사용 시 모든 경우의 해상도를 고려하여 레이아웃을 그려야 하며, 유저의 폰트 크기 설정과 무관하게 화면을 구성하고자 한다면 dp로 사이즈를 명시하는 것을 권장합니다. (참고: [안드로이드 가이드 문서](https://developer.android.com/guide/topics/resources/more-resources#Dimension))

### 액티비티 클래스
`BaseLockerActivity`를 상속받아서 잠금화면 액티비티 클래스를 생성하고, 초기화 함수(BuzzScreen.init)의 3번째 파라미터에 생성한 액티비티 클래스를 지정해줍니다. 액티비티 내에서 구현해야하는 필수 요소는 **슬라이더, 시계**이며 그외는 선택에 따라 직접 구현하면 됩니다.

#### `AndroidManifest.xml` 설정
`BaseLockerActivity`를 상속받은 클래스 이름이 `CustomLockerActivity` 인 경우
```Xml
<manifest>
    <application>
        ...
        <activity
            android:name=".CustomLockerActivity"
            android:excludeFromRecents="true"
            android:launchMode="singleTask"
            android:screenOrientation="portrait"
            android:taskAffinity="${applicationId}.Locker" 
            android:resizeableActivity="false" />
    </application>
</manifest>

```
> * excludeFromRecents, launchMode, screenOrientation, taskAffinity 속성은 반드시 위의 값으로 설정되어야 합니다.
> * `android:resizeableActivity="false"` 의 경우 일부 삼성 단말에서 잠금화면 액티비티 사이즈 조절이 가능한 현상을 막기 위함으로, optional 한 항목입니다.

#### 슬라이더
슬라이더는 잠금화면과 독립적인 뷰이기 때문에 잠금화면과의 연동을 위해서는 크게 두 가지 작업을 해야 합니다.
- 좌/우 슬라이더 선택에 따른 리스너 등록 : `Slider.setLeftOnSelectListener` , `Slider.setRightOnSelectListener` 를 통해 좌/우 선택에 따른 리스너를 등록해야 합니다. 좌/우 선택 이벤트 발생시에 잠금해제(unlock) 함수를 호출하거나 링크이동(landing) 함수를 호출합니다.
- 좌/우 포인트 업데이트 : 캠페인 롤링 시 각각의 캠페인에 따라 화면에 표시되는 좌/우 포인트 변경이 필요합니다. 캠페인 롤링 시 캠페인이 변할 때마다 `BaseLockerActivity` 내의 함수인 `onCurrentCampaignUpdated` 가 호출되므로 이를 오버라이딩하여 이 함수의 파라미터로 전달되는 campaign 정보를 이용해 `Slider.setLeftText`와 `Slider.setRightText`를 통해 포인트 정보를 업데이트 해야 합니다.

#### 시계
레이아웃에서 배치한 뷰를 시간변화에 따라 업데이트 해줍니다. 시간이 분 단위로 업데이트 될때마다 `BaseLockerActivity` 내의 함수인 `onTimeUpdated`가 호출되므로 이를 오버라이딩하여 이 함수의 파라미터로 전달되는 시간 정보를 이용해 time, am/pm, date 등의 정보를 업데이트해야 합니다.

> 주의 - 잠금화면 액티비티에서 `onCurrentCampaignUpdated` 와 `onTimeUpdated` 를 오버라이딩하여 구현하지 않으면 오류가 발생하므로 반드시 구현해야 합니다. 구체적 사용 예시는 샘플 내의 **CustomLockerActivity.java** 를 참고하세요.

#### 추가적으로 제공되는 기능

##### 전/후 페이지 유무 표시
잠금화면 터치시에 전/후 페이지 유무를 표시할 수 있습니다. 이를 위해서는 `setPageIndicators` 를 호출하여 표시할 뷰를 지정해줍니다.

Method prototype(in BaseLockerActivity)
```Java
// previous : 이전 페이지가 존재할 경우 표시할 뷰
// next : 이후 페이지가 존재할 경우 표시할 뷰
protected void setPageIndicators(View previous, View next) {
    ...
}
```

사용 예시
```Java
setPageIndicators(
	findViewById(R.id.locker_arrow_top),
	findViewById(R.id.locker_arrow_bottom)
);
```

##### 임프레션 및 클릭 이벤트 트래킹
`setOnTrackingListener()` 를 이용하여 TrackingListener를 설정해 임프레션, 클릭시 원하는 기능을 구현할 수 있습니다.

사용 예시
```Java
setOnTrackingListener(new OnTrackingListener() {

	@Override
    public void onImpression(Campaign campaign) {
    	//Impression 시 원하는 기능 구현
	}

    @Override
    public void onClick(Campaign campaign) {
    	//Click 시 원하는 기능 구현
    }

});
```

##### 잠금화면 캠페인 전환 효과 커스터마이즈
`setPageTransformer()` 를 통해 잠금화면 캠페인의 전환 효과를 커스터마이징 할 수 있다. 파라미터로 퍼블리셔가 구현한 ViewPager.PageTransformer 를 전달합니다.

- ViewPager 의 PageTransformer 를 설정하는 방법은 [안드로이드 가이드 문서](http://developer.android.com/intl/ko/reference/android/support/v4/view/ViewPager.PageTransformer.html#transformPage(android.view.View, float))를 참조합니다.

Method prototype(in BaseLockerActivity)
```Java
protected void setPageTransformer(ViewPager.PageTransformer transformer) {
    ...
}
```

사용 예시
```Java
setPageTransformer(new ViewPager.PageTransformer() {
    @Override
    public void transformPage(View page, float position) {
        if (Build.VERSION.SDK_INT >= 11) {
            int pageHeight = page.getHeight();
            if (0 <= position && position <= 1) {
                page.setTranslationY(pageHeight * -position + (position * pageHeight / 4));
            }
        }
    }
});
```

##### 적립 시도 성공 및 실패 알림 기능
`OnPointListener` 인터페이스를 통해 포인트 적립 시도가 성공적으로 발생했을 때(onSuccess), 유저의 네트워크 에러로 현재 적립 시도가 불가능할 때(onFail) 에 대해 알림을 구현할 수 있습니다. 구현된 interface를 `setOnPointListener(OnPointListener listener)` 메소드를 통해 등록하여 사용합니다.
> setOnPointListener(OnPointListener pointListener) 메소드는 `BuzzScreen` class에 정의되어 있습니다. 따라서 사용할 때는 `BuzzScreen.getInstance().setOnPointListener(...)` 으로 사용해야 합니다. 반드시 `BuzzScreen.init()` 호출 이후 호출해야 합니다.

```Java
interface OnPointListener {
    void onSuccess(PointType type, int points);
    void onFail(PointType type);
}
```
- PointType : 해당 포인트가 발생한 원인에 따라 UNLOCK(잠금해제 - 오른쪽 스와이프), LANDING(페이지 랜딩 - 왼쪽 스와이프) 두가지 중 하나로 정해져 전달됩니다.

- **주의**
	- 알림으로 뜨는 포인트는 즉시 적립 가능한 포인트만을 의미합니다. 회원가입, 앱 실행형 등 액션을 마쳐야 적립이 이루어지는 광고의 경우 알림을 주지 않습니다.
	- 이러한 상황에 대해서도 알림을 구현하려고 하는 경우에는 `OnTrackingListener` 의 `onClick(Campaign campaign)` 메소드를 이용해서 처리할 수 있습니다.([임프레션 및 클릭 이벤트 트래킹](#임프레션-및-클릭-이벤트-트래킹)을 참고하세요.)

	> onClick 의 파라미터로 전달되는 캠페인에 대해 `campaign.getActionPoints()`를 통해 액션형 포인트를 얻은 후, 이 값이 0보다 크다면 해당 캠페인은 액션형 캠페인이므로 이 정보를 통해 알림을 직접 구현합니다.

사용 예시
```Java
BuzzScreen.getInstance().setOnPointListener(new OnPointListener() {

    @Override
    public void onSuccess(PointType type, int points) {
        // 적립 요청 성공 메세지
        Toast.makeText(getApplicationContext(), points + " p 적립 요청이 완료되었습니다.", Toast.LENGTH_LONG).show();
    }

    @Override
    public void onFail(PointType type) {
        // 포인트 적립 실패 메세지
        Toast.makeText(getApplicationContext(), "네트워크 문제로 적립되지 않았습니다", Toast.LENGTH_LONG).show();
    }

});
```

## 프로세스 분리
참고 샘플 : **sample/multiProcess**
> 반드시 샘플을 확인하고 실제 자신의 코드에 적용바랍니다.

버즈스크린을 동작시키는 서비스는 항상 실행 중인 상태를 유지하고 있습니다. 이 때문에 버즈스크린 서비스가 매체사 앱(버즈스크린을 연동하려는 앱)과 같은 프로세스 내에서 동작하는 경우, 프로세스 단위 메모리 관리가 같이 되고, 이 때문에 메모리 사용량이 높게 측정 될 수 있습니다. 이를 막기 위해서는 버즈스크린 서비스가 실행되는 프로세스를 분리해야 합니다. 단, 잠금화면 기능을 별도의 프로세스로 분리하는 멀티 프로세스 기능은 앱의 기능 중 일부와 충돌을 발생시킬 수 있습니다. 특히, 앱에서 기존에 admob/appnext/altamob SDK를 사용 중이었다면, 잠금화면과 충돌이 발생할 수 있습니다. 이 경우 앱에서는 광고가 정상적으로 처리되지 않을 수 있으며, 해결이 어려운 사항은 버즈빌 기술지원 부서에 문의해주시기 바랍니다.

### 적용 방법
`build.gradle`에서 `compile 'com.buzzvil:buzzscreen:1.+'` 대신 `compile 'com.buzzvil:buzzscreen-multi-process:1.+'` 를 추가합니다.

```
dependencies {
    // compile 'com.buzzvil:buzzscreen:1.+'
    compile 'com.buzzvil:buzzscreen-multi-process:1.+'
}
```

#### 잠금화면 커스터마이징 사용하는 경우 추가 작업
커스터마이징한 잠금화면 액티비티도 분리된 프로세스에서 동작해야 하기 때문에 `android:process=":locker"`를 AndroidManifest.xml 내의 커스터마이장한 잠금화면 속성에 아래와 같이 추가해야 합니다.
커스터마이장한 잠금화면이 CustomLockerActivity 인 경우
```Xml
<manifest>
    <application>
        ...
        <activity
            android:name=".CustomLockerActivity"
            android:excludeFromRecents="true"
            android:launchMode="singleTask"
            android:process=":locker"
            android:screenOrientation="portrait"
            android:taskAffinity="${applicationId}.Locker" />
    </application>
</manifest>
```

> **프로세스 적용 분리시 주의사항** : 잠금화면이 매체사 앱과는 다른 프로세스에서 구동되기 때문에 커스터마이징한 잠금화면에서 매체사 앱과 연관된 작업을 진행할 때에는 구현에 주의를 요합니다.

## 추가 기능
반드시 사용할 필요는 없지만 잠금화면 유저경험을 위해 제공하는 간단한 기능 모음입니다.

### 잠시 쉬기
버즈스크린을 일시적으로 꺼두기 위해 사용할 수 있는 기능입니다.

#### 일시적으로 잠금화면을 비활성화하는 기능
* 버즈스크린이 활성화된 상태에서 아래 함수를 호출하면, 해당되는 조건에 따라 일시적으로 버즈스크린이 잠금화면에 나타나지 않습니다. 각각 `snoozeForSecs` 후 또는 재부팅 후에 다시 자동으로 버즈스크린이 보이게 됩니다.
    * `BuzzScreen.getInstance().snooze(int snoozeForSecs)`: `snoozeForSecs` 초 동안 비활성화
    * `BuzzScreen.getInstance().deactivateUntilReboot()` : 재부팅될 때까지 비활성화 (**주의** : BuzzScreen SDK 1.8.9.0 이상에서 사용 가능)
> 일시적 비활성화 후에 `BuzzScreen.getInstance().activate()` 를 호출하면 바로 다시 잠금화면이 보이게 됩니다.

#### 일시적 비활성화 상태 확인 기능
* `BuzzScreen.getInstance().isSnoozed()` : 현재 버즈스크린이 `snoozeForSecs` 초 동안 쉬는 상태인지 확인할 수 있습니다.
* `BuzzScreen.getInstance().isDeactivatedUntilReboot()` : 현재 버즈스크린이 재부팅 전까지 쉬는 상태인지 확인할 수 있습니다. 
> 버즈스크린이 보여지는 조건 : `BuzzScreen.getInstance().isActivated() && !BuzzScreen.getInstance().isSnoozed() && !BuzzScreen.getInstance().isDeactivatedUntilReboot()`

<br>

### 광고/컨텐츠 피드백
유저가 잠금화면 상의 광고나 컨텐츠, 혹은 컨텐츠 채널에 대해 피드백을 할 수 있는 기능입니다. <br> 잠금화면 상에 노출된 소재 별 세부적인 기능 및 적용 방법은 아래와 같습니다.

**세부 기능**

> 참고: [유저 플로우](https://drive.google.com/open?id=13AFMhzZaI3kH9V3ccaQxDKNydASgWS8n)

- 광고

    |기능|설명|
    |--------|--------|
    |광고 숨기기|해당 광고 즉시 노출 중단|
    |광고 신고하기|신고 사유 선택 후 즉시 노출 중단|
    |이 광고가 표시되는 이유는?|(Adchoice url이 있을 경우 표시) <br> 외부 브라우저로 해당 광고의 Adchoice url을 로드|

- 컨텐츠

    |기능|설명|
    |--------|--------|
    |컨텐츠 숨기기|해당 컨텐츠 즉시 노출 중단|
    |컨텐츠 신고하기|신고 사유 선택 후 즉시 노출 중단|
    |"컨텐츠 채널"의 컨텐츠 숨기기|해당 컨텐츠 채널의 모든 컨텐츠가 롤링 목록에서 즉시 제거됨|
    |숨긴 채널 보기|(컨텐츠 채널을 1개 이상 숨겼을 경우 표시) <br> 숨긴 채널 목록에서 특정 채널을 체크하면 숨김이 해제되며, 다음 할당 시부터 해당 컨텐츠 채널의 컨텐츠 재노출|
	> "컨텐츠 채널"이란? <br> 잠금화면에 컨텐츠를 제공하는 매체사를 의미합니다. 매체사에 따라 뉴스, 건강, 연예 등 여러 카테고리의 컨텐츠를 제공할 수 있으며, 위 기능으로 하나의 컨텐츠 채널을 숨기면 카테고리를 불문하고 해당 채널의 모든 컨텐츠가 필터링됩니다.

- 디폴트 이미지: 다이얼로그 박스에 "이 화면이 표시되는 이유는?" 메뉴가 뜨며, 클릭 시 디폴트 이미지가 뜨는 원인 및 해결 방안을 안내합니다.
	> 디폴트 이미지란? `BuzzScreen.init()`에서 호출하는 `imageResourceIdOnFail`, 즉 네트워크 에러 혹은 일시적으로 잠금화면에 보여줄 캠페인이 없을 경우 나타나는 이미지입니다.

**사용 예시**

잠금화면 UI에 해당 기능을 위한 버튼을 구현하고, 해당 버튼의 `onClickListener`에서 `showLockerContextMenu()` 를 호출합니다.
- 샘플 코드
```Java
findViewById(R.id.locker_menu).setOnClickListener(new View.OnClickListener() {

    @Override
    public void onClick(View v) {
        showLockerContextMenu();
    }
});
```

- 메뉴 아이콘 속성 사용 예제
```Xml
<ImageButton
    android:id="@+id/locker_menu"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignParentRight="true"
    android:layout_marginRight="16dp"
    android:padding="16dp"
    android:background="@drawable/bs_locker_icon_menu"/>
```

<br>

### 광고:컨텐츠 비율 설정
잠금화면 상하단 스크롤 시 화면에 나오는 광고와 컨텐츠의 비율을 조절할 수 있는 기능입니다. 단, 광고가 나올 순서에 노출 가능한 광고가 없을 경우 Backfill로 컨텐츠가 노출됩니다. 유저에게 UI를 오픈하여 직접 설정값을 선택하도록 할 수도 있습니다. 

#### 1) 설정값 선택
`BuzzScreen.getInstance().setSettings(BuzzScreen.Settings.PAGE_DISPLAY_RATIO, String page_display_ratio)`
- `page_display_ratio` : 설정할 **광고:컨텐츠** 비율. 아래 값들 중 선택 가능
    - `"1:1"`
    - `"1:2"`
    - `"1:3"`

#### 2) 설정된 값 확인
`BuzzScreen.getInstance().getSettings(BuzzScreen.Settings.PAGE_DISPLAY_RATIO)`
- 세팅된 `String page_display_ratio` 값을 리턴
- 위 1번의 `setSettings()` 로 설정한 값이 없을 경우 `null` 리턴

<br>

### 동영상 광고 자동재생 설정
버즈스크린에 노출되는 동영상 광고의 자동재생 여부를 유저가 직접 선택할 수 있는 기능입니다. 유저가 선택한 설정값은 유닛의 자동재생 설정값에 우선합니다.

#### 1) 설정값 선택
- 인앱, 잠금화면 상 등에 자동재생 여부 설정 가능한 UI 구현
- `BuzzScreen.getInstance().setAutoplayType(enum AutoplayType)` : 자동재생 설정값을 파라미터로 전달합니다. 선택 가능한 값은 아래와 같습니다.
    - `BuzzScreen.AutoplayType.ENABLED` : 항상 자동재생
    - `BuzzScreen.AutoplayType.ON_WIFI` : 와이파이에서만 자동재생
    - `BuzzScreen.AutoplayType.DISABLED` : 자동재생하지 않음

#### 2) 설정된 값 확인
`BuzzScreen.getInstance().getAutoplayType()`
- 세팅된 `AutoplayType` 값을 리턴
- 위 1번의 `setAutoplayType()`로 설정한 값이 없을 경우 `null` 리턴

### 3) 재생되고 있는 동영상의 현재 설정값 표시
`onVideoAutoplay(AutoplayState autoplayState)`
- 재생중인 동영상의 현재 설정값이 autoplayState 파라미터를 통해서 들어옴
- autoplayState 값에 따라 이용자에게 메세지를 표시

**사용 예시**

잠금화면 UI에 해당 기능을 위한 버튼을 구현하고, 해당 버튼의 `onClickListener`에서 `showLockerContextMenu()` 를 호출합니다.
- 샘플 코드
```Java
protected void onVideoAutoplay(AutoplayState autoplayState) {
    int messageResourceId;
    switch (autoplayState) {
        case AutoPlay:
            messageResourceId = R.string.autoplay_enabled_always;
            break;
        case AutoPlayOnWIFI:
            messageResourceId = R.string.autoplay_enabled_on_wifi;
            break;
        case NotAllowed:
            messageResourceId = R.string.autoplay_disabled;
            break;
        default:
            return;
    }
    final Snackbar snackbar = Snackbar.make(findViewById(android.R.id.content), messageResourceId, Snackbar.LENGTH_SHORT);
    ...
    snackbar.show();
}
```
### 배터리 최적화 옵션 끄기
안드로이드 P 정책에 따라, 기기가 배터리 최적화 대상으로 설정되면 버즈스크린 앱의 동작이 제한되어 잠금 화면이 뜨지 않을 수 있습니다. 안내 메시지를 띄워서 유저가 직접 배터리 최적화 대상에서 버즈스크린 앱을 제외하도록 유도할 수 있습니다.

#### 안내 메세지 보여주는 옵션 설정
- 아래 함수를 Mainactivity의 onCreate()에서 호출을 합니다.
- `showBatteryGuideIfNeeded(Activity MainActivity, View view)`: 안내 메시지가 보일 액티비티와 뷰를 파라미터로 전달합니다.
    - `MainActivity`: 안내 메시지가 보일 메인 액티비티
    - `view`: 해당 액티비티의 view

> 액티비티의 테마가 AppCompat 테마일 경우, Snackbar 가 나오고 다른 테마일 경우, Dialog가 나오게 되며 두번째 파라미터인 view는 사용되지 않습니다.

**사용 예시**
- 샘플 코드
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