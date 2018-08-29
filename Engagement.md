# Engagement 연동 사항
배경을 해당 가이드는 M앱에서의 BuzzScreen을 다시 on하여 유저의 잠금화면 opt-in 비율을 높이고, 이를 통한 L앱의 유저 증대에 그 목적이 있습니다. 

## 0, 기본 개요
[튜토리얼 레이아웃 이미지 추가 예정]
SDK에서 함수로 제공되는 튜토리얼 기능은 버튼 클릭 방식으로 넘어가도록 구성되어 있습니다. 퍼블리셔는 아래의 메소드를 사용하여 튜토리얼 이미지 및 버튼의 리소스를 설정 할 수 있으며, 별도의 튜토리얼 이미지나 버튼 디자인을 제작하지 않는 경우 Sample App에 구현되어있는 튜토리얼 이미지와 버튼의 리소스를 M앱내 리소스에 포함시켜 사용합니다.

## 1. 적용 방법
아래의 메소드는 BuzzScreen SDK 버젼 XXXX 이상부터 사용할 수 있습니다. build.gradle에 BuzzScreen dependency의 버젼을 명시하여 사용하는 경우, XXXX버젼으로 변경해야합니다. 
```
dependencies {
    ...
    compile 'com.buzzvil:buzzscreen:1.8.5.1'     // 버젼 변경 필요!!!
    ...
}
```

## 2. 추가되는 메소드
새 버젼의 BuzzScreen SDK에서는 잠금화면 Tutorial을 쉽게 적용할 수 있도록 아래의 메소드를 추가적으로 제공합니다. 이 메소드는 `BuzzScreen.getInstance().activate()` 전에 호출해야하며, 호출 된 경우에는 잠금화면을 최초로 activate할때 튜토리얼 이미지들을 순서대로 노출합니다.
- `useTutorial()` : 튜토리얼 이미지 및 버튼 리소스를 설정 할 수 있는 함수입니다. 파라미터는 다음과 같습니다.
    - List<Integer> imageDrawables : 튜토리얼 이미지 리소스의 List. 해당 List의 순서대로 최초 잠금화면 실행시 튜토리얼 이미지가 잠금화면 위에 overlay되어 보여지게 됩니다.
    - int buttonDrawable : 튜토리얼에 포함되는 버튼의 디자인을 변경하고 싶은 경우 이 파라미터를 추가합니다. 

**사용 예시**
```Java
// 예시 추가 예정 
public void useTutorial(@NonNull List<Integer> imageDrawables, int buttonDrawable)
    
```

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