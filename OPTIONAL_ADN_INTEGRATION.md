# Optional : ADN 연동 가이드
아래의 가이드는 버즈스크린 SDK 연동에 앞서 미리 승인을 받은 퍼블리셔에 한해 추가되는 Adnetwork 연동 가이드 입니다. 해당 Adnetwork을 추가하기 위해서는 꼭 버즈빌 BD팀과 협의가 필요하며, 승인되지 않은 퍼블리셔가 사용할 경우 연동상에 문제가 발생 할 수도 있습니다.

## 1. Mopub - KR
버즈스크린 SDK의 Mopub mediation library를 연동하는 방법입니다. 
* Mopub은 연동전 승인이 *반드시* 이루어져야하므로 담당 BD 매니저와 상의 후 적용되어야합니다. 
* Mopub SDK는 **버즈스크린 SDK 버젼 1.7.0 이상** 에서만 연동 가능합니다.

### 모듈 내의 `build.gradle` 에 다음 코드를 추가합니다.

```Gradle
repositories {
    //maven { url "https://dl.bintray.com/buzzvil/buzzscreen/" } //BuzzScreen SDK 1.8.5.1 이하 버젼 사용인 경우
    maven { url "https://dl.bintray.com/buzzvil/maven/" } //BuzzScreen SDK 1.8.9.0 이상 버젼 사용인 경우
    
}

...

dependencies {
    //implementation 'com.buzzvil.buzzscreen.ext:mediation-mopub:5.00.0.1'//BuzzScreen SDK 1.8.5.1 버젼 사용인 경우
    implementation 'com.buzzvil.mediation:sdk-mopub:5.5.0.0' //BuzzScren SDK 1.8.9.0 이상 버젼 사용인 경우
}

```

### `AndroidManifest.xml` 에 다음 코드를 추가합니다.
아래 코드 중 `android:value`의 `<unit_id>` 부분에 버즈빌 BD 매니저로부터 수령한 값을 삽입합니다. 
> **주의사항** : `android:name` 부분의 코드는 수정하지 않습니다.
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

#### App의 minSDKversion이 14인 경우
**주의** : 
버즈스크린 SDK는 minSDK 15를 적극 권장하고 있으나, 불가피한 경우 [FAQ 페이지](https://github.com/Buzzvil/buzzscreen-sdk-publisher/wiki/FAQ#minsdk%EB%A5%BC-14%EB%A1%9C-%EB%B3%80%EA%B2%BD%ED%95%A0-%EC%88%98-%EC%9E%88%EB%82%98%EC%9A%94)를 참고하시어 앱의 `AndroidManifest.xml`에서 mopub 라이브러리를 override하면 됩니다.


<br>

## 2. Adfit - KR
버즈스크린 SDK의 Adfit mediation library를 연동하는 방법입니다. 
* Adfit SDK는 **버즈스크린 SDK 버젼 1.9.2.3 이상** 에서만 연동 가능합니다.

### 모듈 내 `build.gradle`에 다음 코드를 추가합니다.
```Gradle
repositories {
    maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' }
}

...

dependencies {
    implementation "com.buzzvil.mediation:sdk-adfit:3.0.6.1"
}
```

### `AndroidManifest.xml` 에 다음 코드를 추가합니다.
`BaseLockerActivity` 또는 해당 액티비티를 상속받은 클래스에 아래 코드를 추가합니다. 

* 예) `BaseLockerActivity`를 상속받은 클래스 이름이 `CustomLockerActivity`인 경우
```Xml
<manifest>
    <application>
        ...
        <activity
            android:name=".CustomLockerActivity"
            android:configChanges="orientation" />
    </application>
</manifest>
```

<br>

## 3. Admob
버즈스크린 SDK의 Admob mediation library를 연동하는 방법입니다. 
* Admob SDK는 **버즈스크린 SDK 버젼 1.9.3.0 이상** 에서만 연동 가능합니다.

### 모듈 내 `build.gradle`에 다음 코드를 추가합니다.
```Gradle
repositories {
    maven { url "https://dl.bintray.com/buzzvil/maven/" }
}

...

dependencies {
    implementation "com.buzzvil.mediation:sdk-admob:17.1.1.0"
}
```
> **주의사항** : `com.google.android.gms:play-services-ads` 라이브러리가 최종적으로 17.1.1 버전으로 resolve 되도록 설정해주어야 합니다. 

### `AndroidManifest.xml` 에 다음 코드를 추가합니다.
아래 코드 중 `android:value`의 `<app_id>` 부분에 버즈빌 BD 매니저로부터 수령한 값을 삽입합니다. 
> **주의사항** : `android:name` 부분의 코드는 수정하지 않습니다.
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