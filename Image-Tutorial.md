# Image Tutorial
Users can learn how to use BuzzScreen easily by going over this image tutorial.
This tutorial gives users the knowledge of BuzzScreen's basic use such as swipe left, swipe right and swipe up.

## 0. Basic User Flow
![튜토리얼 레이아웃 예시 이미지](tutorial.png)

This image tutorial progresses step by step every time when a user clicks a button. Publishers can add custom tutorial images and button. If you don't have custom tutorial images and buttons, please include the default tutorial images and buttons in Sample App to your app.

> **Note** : The button used in image tutorial is in the fixed position like the example above. If you want to change the position of the button, you may need to make your own tutorial instead of using the image tutorial provided by BuzzScreen SDK.
 

## 1. How to apply
The method below can be used in BuzzScreen SDK 1.8.9.1 and above. If you specify the version name in build.gradle, please use BuzzScreen SDK 1.8.9.1 and above
> **Caution** Starting from BuzzScreen SDK 1.8.9.0, repositories URL and the name/route of mediation dependency have been changed.

```
dependencies {
    ...
    implementation 'com.buzzvil:buzzscreen:1.9.5.8'
    ...
}
```

## 2. The Methods That Need to be Added
The method below should be called prior to calling `BuzzScreen.getInstance().activate()`. After calling the method, tutorial images will display sequentially only when BuzzScreen is activated initially.
- `useTutorial()` : this method is for setting up images and button used for image tutorial. The required parameters are as follows.
    - List<Integer> imageDrawables : The list of image resources. The tutorial image will be overlaid on the lock screen in the order of this list.
    - int buttonDrawable : When you want to change the default button, please use this parameter.

**Example**
```Java
public class MainActivity extends Activity {
    ...

    // To add tutorial image resources to List
    List<Integer> tutorialResIds = new ArrayList<>();
    tutorialResIds.add(R.drawable.lockscreen_tutorial_1);
    tutorialResIds.add(R.drawable.lockscreen_tutorial_2);
    tutorialResIds.add(R.drawable.lockscreen_tutorial_3);

    // useTutorialCall useTutorial() with List created above and Button
    // The lockscreen can be activated with tutorial only when useTutorial() is called before calling activate().
    BuzzScreen.getInstance().useTutorial(tutorialResIds, R.drawable.lockscreen_tutorial_button);
    BuzzScreen.getInstance().activate();
    ...
}    
```