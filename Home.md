# BuzzScreen SDK for Android
> [English Version Link](README_EN)
* 버즈스크린을 안드로이드 잠금화면 애플리케이션에 연동하기 위한 라이브러리입니다.
* **주의: 구글 정책 변경으로 잠금화면 앱은 잠금화면 기능만을 수행해야 하므로 잠금화면 이외의 목적을 가진 애플리케이션에는 잠금화면을 넣을 수 없습니다.** 기존에 미디어앱 내부에 BuzzScreen SDK를 연동했던 퍼블리셔들은 [마이그레이션 가이드](https://github.com/Buzzvil/buzzscreen-sdk-publisher-migration/wiki)를 참고해 주세요.
* 안드로이드 버전 지원 : Android 4.0.3 (API Level 15) 이상
* 신규 연동을 위해 발급받아야 하는 키 값 들
    * `app_key` : 버즈빌 파트너십 매니저에게 발급받은 어드민에서 확인 가능([`BuzzScreen.init` 메소드에서 필요](#1-초기화--init-호출-및-launch-호출로-이루어집니다))
    * `app_license` : 버즈빌 파트너십 매니저에게 문의([`AndroidManifest.xml` 설정에서 필요](#androidmanifestxml-에-다음-코드를-추가합니다))

* 모든 연동작업 완료 후 연동한 앱 APK 파일을 버즈빌 파트너십 매니저에게 전달 후 승인 과정을 거쳐 라이브하게 됩니다.
> 1.4.0 이전 버전의 SDK를 연동한 퍼블리셔들은 [1.4.0 버전 업그레이드 가이드](MIGRATION-TO-1.4.0)를 참고해 주세요.
      
## 버즈스크린 SDK 연동 가이드 - 기본
버즈스크린을 안드로이드 락스크린 애플리케이션에 탑재하기 위한 기본적인 연동 방법입니다.

참고 샘플 : **sample/basic**
> 반드시 샘플을 확인하고 실제 자신의 코드에 적용바랍니다.

### 준비 사항

락스크린 애플리케이션의 서비스를 위해 기본적으로 필요한 다음과 같은 API 서버가 준비돼야 합니다.
* 로그인 관련 API : 락스크린 앱 로그인을 위한 매체사 API 서버
* 포인트 적립 요청 API : 버즈스크린 서버에서 매체사 서버로 포인트 적립 요청을 보낸 이후 실제 지급을 처리할 매체사 API 서버. 자세한 내용은 [포인트 적립 요청 항목](#3-%ED%8F%AC%EC%9D%B8%ED%8A%B8-%EC%A0%81%EB%A6%BD-%EC%9A%94%EC%B2%AD%ED%8F%AC%EC%8A%A4%ED%8A%B8%EB%B0%B1----%EC%84%9C%EB%B2%84-%EC%97%B0%EB%8F%99)을 참조하세요.
    
### 1. 설정

#### 모듈 내의 `build.gradle` 에 다음 코드를 추가합니다.
> **주의** BuzzScreen SDK 1.8.9.0 이상 버젼부터 repository와 mediation dependency의 경로/이름이 변경되었습니다. 아래 sample을 참조하세요.

```Gradle
repositories {
    //maven { url "https://dl.bintray.com/buzzvil/buzzscreen/" } //BuzzScreen SDK 1.8.5.1 이하 버젼 사용인 경우
    maven { url "https://dl.bintray.com/buzzvil/maven/" } //BuzzScreen SDK 1.8.9.0 이상 버젼 사용인 경우
    maven { url "http://dl.appnext.com/" }
}

...

dependencies {
    implementation 'com.buzzvil:buzzscreen:1.9.5.8'

    implementation 'com.google.android.gms:play-services-base:16.0.1'
    implementation 'com.google.android.gms:play-services-ads:15.0.1'
    implementation 'com.google.android.gms:play-services-location:16.0.0'


    //optional: Mobvista 연동 퍼블리셔의 경우 아래의 코드 추가가 필요하다. 
    //implementation 'com.buzzvil.buzzscreen.ext:mediation-mobvista:8.11.2.0' //BuzzScreen SDK 1.8.5.1 버젼 사용인 경우
    //implementation 'com.buzzvil.mediation:sdk-mobvista:8.11.2.0' //BuzzScren SDK 1.8.9.0 이상 1.9.0.7 미만 버젼 사용인 경우, 아래 주의사항 필히 확인
    implementation 'com.buzzvil.mediation:sdk-mobvista:9.0.2.0' //BuzzScren SDK 1.9.0.7 이상 버젼 사용인 경우
}
```
> 구글플레이에서 2018년 8월 이후 `targetSdkVersion` 을 26으로 강제하는 [정책](https://android-developers.googleblog.com/2017/12/improving-app-security-and-performance.html)을 발표하였습니다. (신규앱: 2018년 8월 적용, 기존 앱 업데이트: 동년 11월 적용) <br>
이에 대응하기 위해 buzzscreen sdk 1.7.1 이상에서 `compileSdkVersion` 26 & `buildToolsVersion` 26.0.2 로 설정하였으니,<br><br>
i) 퍼블리셔 앱도 `compileSdkVersion` 26 & `buildToolsVersion` 26.0.2 로 업데이트해야 buzzscreen 버전 1.7.1 이상을 사용하실 수 있으며 <br>
ii) 퍼블리셔 앱에서 위 두 가지 업데이트가 불가하다면 buzzscreen 버전을 1.7.0 이하로 설정해주시기 바랍니다.<br>
단, gradle 3.x.x. 이상 버전을 사용할 경우 `buildToolsVersion` 은 명시하지 않아도 됩니다.

> `com.google.android.gms:play-services-base`, `com.google.android.gms:play-services-ads` 와 `com.google.android.gms:play-services-location` 에서 사용하는 버전은 앱에서 사용하는 구글 플레이 서비스 버전과 동일하도록 수정바랍니다. 그렇지 않을 경우 컴파일 시에 `com.android.dex.DexException` 등의 에러가 발생할 수 있습니다.

> support library version을 26 이상으로 올렸을 경우, 아래 사항 적용 필요<br>
i) GCM(Google Cloud Messaging)쪽에서 불안정한 동작이 있으므로 play service version을 12 이상으로 올려야 합니다(최신 버전 15.0.1을 권장).<br>
ii) v7 appcompat library version을 26.0.2 이상으로 올려야 합니다.

> **주의사항** : Mobvista Mediation 8.11.2.0 버전에 관하여 <br> 퍼블리셔 앱 내부에 FAN library 를 연동하고 있다면 4.28.0 또는 그보다 낮은 버전이어야 합니다. 안정성을 위해 버즈스크린 SDK 1.9.0.7 이상 & Mobvista Mediation 9.0.2.0 버전을 연동하는 것을 권장합니다.


#### `AndroidManifest.xml` 에 다음 코드를 추가합니다.

##### 메타데이터 설정
```Xml
<manifest>
    <application>
        ...
        <!-- Configuration for BuzzScreen-->
        <!-- BuzzScreen SDK 1.9.5.6 이상 사용 시 아래 app_license 관련 코드는 불필요 -->
        <meta-data
            android:name="app_license"
            android:value="<app_license>" />

        <!-- BuzzScreen SDK 1.9.0.7 이상 사용 시 아래 plist 관련 코드는 불필요 -->
        <meta-data
            android:name="com.buzzvil.locker.mediation.baidu.plist"
            android:value="<plist>" />


        <!--optional: Mobvista 연동 퍼블리셔의 경우 아래의 메타데이터 추가 필요 (BuzzScreen SDK 1.8.5.1 이상)
                      단, BuzzScreen SDK 1.9.3.0 이상 사용 시 아래 app_id 관련 코드는 불필요 -->
        <meta-data
            android:name="com.buzzvil.locker.mediation.mobvista.app_id"
            android:value="<app_id>" />

        <meta-data
            android:name="com.buzzvil.locker.mediation.mobvista.app_key"
            android:value="<app_key>" />

    </application>
</manifest>
```
> * `<app_license>` 는 파트너십 매니저에게 문의 바랍니다. 단, BuzzScreen SDK 1.9.5.6 이상 사용 시에는 불필요합니다.<br>
> * Mobvista 연동 파트너의 경우 `<app_key>`를 추가해야합니다. 파트너십 매니저에게 문의 바랍니다.


##### `BaseLockerActivity` 를 상속받는 액티비티 설정
Dawin 네트워크의 동영상 광고의 정상적인 실행을 위한 코드로, 가로화면에서 광고를 재생한 뒤 락스크린으로 돌아왔을 때 액티비티가 유지되도록 합니다. (BuzzScreen SDK v1.9.2.3 이상) 
* 예) BaseLockerActivity를 상속받은 클래스 이름이 CustomLockerActivity 인 경우
```Xml
<manifest>
    <application>
        ...
        <activity
            android:name=".CustomLockerActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
    </application>
</manifest>
```

#### `style.xml`의 설정을 확인합니다.
Lockscreen Activity의 특정한 style 설정이 Android OS 8.0 버전에서 크래시가 발생할 수 있으므로 확인이 필요합니다.
* 발생 조건: [Android API 26](https://android.googlesource.com/platform/frameworks/base/+/android-8.0.0_r36/core/java/android/app/Activity.java#986)의 설정으로 인해, 아래 조건 모두 충족 시 Crash 발생 
    1. 앱의 `targetSdkVersion` 이 27 이상 
    2. 유저의 디바이스의 OS 버전이 8.0 (API 26)
    3. Lockscreen Activity에 적용된 style에 `windowTranslucent`, `windowIsFloating`,  `windowSwipeToDismiss` 중 1개 이상이 `true`로 설정되어 있을 경우
* 해결 방안
    * `styles.xml` 에서 `windowTranslucent`, `windowIsFloating`,  `windowSwipeToDismiss` 중 `true`로 세팅된 항목을 **제거 또는 `false`로 변경**
```Xml
<resources>
...
    <style name="YourLockScreenTheme" parent="@style/AppTheme">
        <!-- Items below need to be removed or set to false on specific conditions-->
        <item name="android:windowIsTranslucent">false</item>
        <item name="android:windowIsFloating">false</item>
        <item name="android:windowSwipeToDismiss">false</item>
    </style>
</resources>
```

### 2. 메소드 호출
버즈스크린을 안드로이드 앱에 연동하기 위해서는
    **1) 초기화 -> 2) 유저 정보 설정 -> 3) 잠금화면 제어 설정**
의 세 단계를 따라야 합니다.

#### 1) 초기화 : init() 호출 및 launch() 호출로 이루어집니다.
- `BuzzScreen.init()` : Application Class의 onCreate에 추가합니다. 이로써 모든 다른 메소드보다 항상 먼저 호출되도록 할 수 있습니다. 파라미터는 다음과 같습니다.
   - String appKey : SDK 사용을 위한 앱키로, 버즈스크린 어드민에서 확인 가능합니다.
    - Context context : Application context 를 `this` 로 입력합니다.
    - Class<?> lockerActivityClass : 잠금화면 액티비티 클래스. 잠금화면 커스터마이징을 하지 않는 경우 SDK내에서 제공하는 `SimpleLockerActivity.class` 를 설정합니다. 커스터마이징을 하는 경우 직접 구현한 잠금화면 액티비티 클래스를 설정합니다. 자세한 사항은 [버즈스크린 SDK 연동 가이드-고급](ADVANCED-USAGE) 내 '잠금화면 커스터마이징' 설명을 참조하세요.
    - int imageResourceIdOnFail : 네트워크 에러 혹은 일시적으로 잠금화면에 보여줄 캠페인이 없을 경우 보여주게 되는 이미지를 앱 내 리소스에 포함시켜야 하며, 이 이미지의 리소스 아이디를 설정합니다.

     > **주의** : 기존에 사용하던 Application Class가 없이 버즈스크린 연동을 위해 처음으로 Application Class를 생성할 경우 반드시 AndroidManifest.xml에 해당 Application Class를 등록해야 합니다.

```Java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        ...
        // app_key : SDK 사용을 위한 앱키로, 어드민에서 확인 가능
        // SimpleLockerActivity.class : 잠금화면 액티비티 클래스
        // R.drawable.image_on_fail : 네트워크 에러 혹은 일시적으로 잠금화면에 보여줄 캠페인이 없을 경우 보여주게 되는 이미지.
        BuzzScreen.init("app_key", this, SimpleLockerActivity.class, R.drawable.image_on_fail);
    }
}
```

- `BuzzScreen.getInstance().launch()` : 앱 실행시 처음 실행되는 액티비티에 추가해 줍니다.

#### 2) 유저 정보 설정
- `UserProfile` : 유저 정보를 설정할 수 있는 클래스입니다. 유저에게 적립금을 지급하기 위해서는 필수적으로 userId를 설정해야 합니다. userId는 매체사에서 유저를 구분할 수 있는 아이디로 적립금 지급 요청(SDK가 아닌 서버 연동)시에 전달됩니다. 추가적으로 나이, 성별, 지역정보 등을 설정하여 해당 유저에게 맞는 캠페인 타게팅이 가능하게 할 수 있습니다.
- `BuzzScreen.getInstance().getUserProfile()` 을 통해 UserProfile 객체를 얻을 수 있습니다.

##### UserProfile 클래스 내의 메소드 목록
- `setUserId(String userId)` : 유저 아이디 설정
- `setBirthYear(int birthYear)` : 유저의 출생 년도를 4자리의 숫자로 입력하여 나이를 설정합니다.
- `setGender(String gender)` : 성별을 설정한다. 다음과 같은 미리 정의된 String을 통해 형식에 맞춰 성별을 적용해야 합니다.
    - `UserProfile.USER_GENDER_MALE` : 남성인 경우
    - `UserProfile.USER_GENDER_FEMALE` : 여성인 경우
> **주의** : UserProfile에서 지역정보(Region)를 제외한 다른 모든 필드는 필수 항목입니다.
- `setRegion(String region)` : [지역 형식](REGION-FORMAT)에 맞게 지역을 설정합니다.(**선택 항목**)

> BuzzScreen.getInstance().activate() 호출 전에 반드시 유저 정보를 설정해야 합니다.


#### 3) 잠금화면 제어
- `BuzzScreen.getInstance().activate()` : 버즈스크린을 활성화합니다. 이 함수가 호출된 이후부터 잠금화면에 버즈스크린이 나타납니다.

    - activate()를 처음 잠금화면 활성화시 호출하면, 이후부터 자동으로 잠금화면 사이클이 관리되기 때문에 deactivate()을 호출하기 전에 다시 호출할 필요는 없습니다.

    - 버즈스크린을 활성화한 후 Notification area 에 고정된 Notification이 생성된 경우 ["잠금화면 서비스 노티피케이션"](LOCKSCREEN-SERVICE-NOTIFICATION)을 참고하세요.
    
    - 활성화한 후 실제로 잠금화면이 처음 준비가 완료된 시점을 알고 싶을 때, 아래의 interface를 구현하여 activate() 메소드의 파라미터로 넘깁니다. `BuzzScreen.getInstance().activate(ActivateListener listener)`의 형태입니다.
          
        ```Java
        public interface ActivateListener {
            void onReady();// This will be called when the first lockscreen is ready to be shown.
        }
        ```   

- `BuzzScreen.getInstance().deactivate()` : 버즈스크린을 비활성화합니다. 이 함수가 호출되면 더이상 잠금화면에서 버즈스크린이 나타나지 않습니다.
    - `BuzzScreen.getInstance().logout()` : 유저가 로그아웃할 경우 이 함수를 호출합니다. 이 함수는 deactivate() 를 호출하며, 버즈스크린에서 사용하는 유저 정보를 디바이스에서 삭제합니다.

- `BuzzScreen.getInstance().setSettings(BuzzScreen.Settings.FINISH_IN_SEC, int set_seconds)`: 버즈스크린 액티비티가 화면에 뜬 뒤 일정 시간 동안 유저의 활동이 없을 경우 버즈스크린이 화면에서 사라집니다. (v1.9.2.3 이상)
    - `set_seconds` : 유저의 활동이 없는 경우 버즈스크린이 화면에서 사라지게 될 시간 (초 단위)
    - **주의** : `BuzzScreen.init` 이후에 호출해야 합니다.

    **예시**
    - 미설정 시 : 60초 동안 유저 활동이 없을 경우 동작
    - `BuzzScreen.getInstance().setSettings(BuzzScreen.Settings.FINISH_IN_SEC, 30)` : 30초 동안 유저 활동이 없을 경우 동작
    - `BuzzScreen.getInstance().setSettings(BuzzScreen.Settings.FINISH_IN_SEC, 0)` : 해당 기능 동작하지 않음


### 3. 포인트 적립 요청(포스트백)  - 서버 연동
- 버즈스크린은 포인트 적립이 발생했을 때 직접 유저들에게 포인트를 지급하는 것이 아닙니다. 버즈스크린 서버에서는 매체사 서버로 포인트 적립 요청을 보낼 뿐이며, 실제 지급은 매체사 서버에서 처리합니다.
- 포인트 적립 요청에 대한 처리 방법은 [포인트 적립 요청 연동 가이드](POSTBACK)를 참고하세요.

> 포인트 적립 알림 푸쉬를 유저에게 보내고 싶은 경우에는 포인트 적립 요청을 받고 매체사에서 직접 푸쉬를 전송합니다.

#### 포인트 적립 요청 흐름
![Task Flow](postback_flow.png)

### 4. 추가 기능
- 다음과 같은 기능이 필요할 때는 ["버즈스크린 SDK 연동 가이드-고급"](ADVANCED-USAGE)을 참고하세요.
    - 잠금화면 커스터마이징 : 시계 및 하단 슬라이더 UI 변경, 위젯 추가
    - 프로세스 분리 : 메모리의 효율적 사용을 위해 프로세스 분리 지원

- 유저에게 할당되는 광고의 타게팅 정보를 커스터마이징 하려고 할 때는 ["버즈스크린 커스텀 타게팅"](CUSTOM_TARGETING)을 참고하세요.

- Lockscreen Service Notification 설정을 위해서는 ["잠금화면 서비스 노티피케이션"](LOCKSCREEN-SERVICE-NOTIFICATION)을 참고하세요.

