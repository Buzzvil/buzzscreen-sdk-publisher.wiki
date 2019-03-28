# Interactive Tutorial 연동 사항
Interactive tutorial은 유저들이 자연스럽게 L app 잠금화면을 경험하고 잠금화면의 value를 인식하게 함으로써 L app 설치를 유도하는 것에 그 목적이 있습니다.

## 0. 디자인 및 진행 방식
![인터액티브 튜토리얼 레이아웃 예시 이미지](interactive.png)
Interactive guide의 진행 방식은, 움직이는 손 이미지를 따라 스와이프 하거나 클릭하면서 진행되는 방식과,  ‘다음’을 눌러서 진행하는 방식으로 나눠집니다.

## 1. 적용 방법
아래의 메소드는 BuzzScreen SDK 버젼 1.9.5.7 이상부터 사용할 수 있습니다. build.gradle에 BuzzScreen dependency의 버젼을 명시하여 사용하는 경우, 1.9.5.7 이상 버전으로 변경해야합니다.

## 2. 추가되는 메소드
잠금화면 Interactive tutorial를 쉽게 적용할 수 있도록 아래의 메소드를 추가적으로 제공합니다. 이 메소드는  `BuzzScreen.getInstance().activate()`  전에 호출해야하며, 호출 된 경우에는 잠금화면을 최초로 activate할때 Configuration에 따른 Guide를 노출합니다.

- `setInteractiveGuide`: Interactive guide 설정을 할 수 있는 함수입니다. 파라미터로 InteractiveGuideConfig클래스의 instance를 받습니다.
- `InteractiveGuideConfig`: Interactive guide가 어떻게 보여질지 설정하는 클래스 입니다.
    -  Enabled: Interactive guide를 활성화/비활성화 할 수 있습니다.
    - Type: InteractiveGuideConfig.Type.Migration으로 설정해야 합니다.
    - LandingUrl: Interactive guide의 맨 마지막 단계에서 L app을 다운로드 할 수 있는 링크를 여기서 설정합니다. L app의 playstore 링크를 넣으면 됩니다.
    - LandingImageUrl: 맨 마지막 단계에서 L app으로 다운로드 하는 팝업이 보여지는데 이 때 보여줄 creative의 url을 설정합니다.
    - LandingImageResourceId: LandingImageUrl과 같은 곳에 보여줄 이미지를 url이 아닌 resource로 설정할 수 있습니다. LandingImageUrl과 LandingImageResourceId 둘다 설정되어 있다면 LandingImageUrl이 우선순위를 갖습니다.
    - DurationInHour: Interactive guide가 최대 몇시간 동안 보여질 지 설정합니다. 기본은 step 5의 팝업이 노출된 후부터 24시간으로 설정되어 있으며 0으로 설정할 경우 계속 노출되게 됩니다.

**사용 예시**
```Java
public class MainActivity extends Activity {
    ...
    InteractiveGuideConfig interactiveGuideConfig = new InteractiveGuideConfig.Builder()
    .setEnabled(true)
    .setType(InteractiveGuideConfig.Type.Migration)
    .setLandingUrl("https://play.google.com/store/apps/details?id=com.buzzvil.adhours")
    .setLandingImageUrl("image_url")
    .setDurationInHour(24)
    .build();
    BuzzScreen.getInstance().setInteractiveGuide(interactiveGuideConfig);
    ...
} 
```
Interactive Guide의 자연스러운 플로우를 사용하기 위해서 Buzzscreen에 새롭게 추가된 card view landing을 사용하기를 권장합니다. 이 메소드는 `BuzzScreen.getInstance().activate()` 전에 호출해야 합니다.

**사용 예시**
```Java
public class MainActivity extends Activity {
    ...
    BuzzScreen.getInstance().setCardViewEnable(true);
    ...
}
```
### Customize
퍼블리셔는 아래의 메소드를 사용하여 튜토리얼 이미지 및 버튼의 리소스를 설정 할 수 있으며, 별도의 튜토리얼 이미지나 버튼 디자인을 제작하지 않는 경우 Sample App에 구현되어있는 튜토리얼 이미지와 버튼의 리소스를 M앱내 리소스에 포함시켜 사용합니다.

Interactive guide에 쓰이는 색을 resource 파일에 추가하여 사용할 수 있습니다. 별도로 제작하지 않는 경우, Sample App에 구현되어 있는 색을 사용할 수 있습니다.

- `interactive_guide_primary_color`: 주로 쓰이는 색
- `interactive_guide_secondary_color`: 마지막 스텝에서 Download 버튼에 쓰이는 색

**사용 예시**
```Xml
<resources>
    ...
    <color name="interactive_guide_primary_color">#007DD6</color>
    <color name="interactive_guide_secondary_color">#007DD6</color>
    ...
</resources>
```
1~5 단계의 각 단계별 description 도 resource 파일에 추가하여 변경가능합니다. 별도로 제작하지 않는 경우, Sample App에 구현되어 있는 description을 사용할 수 있습니다.

- `bs_migration_guide1_description`
- `bs_migration_guide2_description`
- `bs_migration_guide3_description`
- `bs_migration_guide4_description` 
- `bs_migration_guide5_description`: 웰컴 리워드를 운영하지 않을 때 쓰입니다.
- `bs_migration_guide5_description_reward`: 웰컴 리워드를 운영할 때 쓰입니다.
- 웰컴 리워드 지급액이 들어가게 되는 `__reward__`가 포함되어야 합니다. ex. "이제 앱을 설치하고\n웰컴 포인트 __reward__원 가져가세요!"
- 두 description은 모두 필수적으로 필요하며, 만일 웰컴 리워드를 운영함에도 튜토리얼 상에 노출되길 원하지 않는 경우에는 두 description을 동일하게 설정하면 됩니다.

## 3. 추가 변경 사항
새 버젼의 BuzzScreen SDK를 적용하여 M앱의 잠금화면을 다시 activate하는 경우, 아래의 사항을 추가적으로 변경해주어야 합니다.
- `BuzzScreen.init()` : 기존 Application Class의 onCreate에 추가된 이 함수의 parameter 중 하나인 `String appKey`를 새로 발급받은 값으로 변경해주어야합니다. 이 변경은 M앱의 init부분에만 해당하는것이며, L앱은 변경없이 기존에 사용하던 app key값을 사용합니다. 새로 적용되어야 하는 값은 BD 매니저에게 문의 바랍니다. 

```Java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        ...
        // app_key : 새로 발급 받은 값으로 교체 필요
        BuzzScreen.init("app_key", this, SimpleLockerActivity.class, R.drawable.image_on_fail);
    }
}
```

> **주의** : migration-host와 migration-client의 `build.gradle`에 추가되었던 `matifestPlaceholders`에 사용된 app key는 변경되지 않습니다.

```groovy
android {
    defaultConfig {
        manifestPlaceholders = [buzzScreenAppKey:"my_app_key"]
    }
}
```
