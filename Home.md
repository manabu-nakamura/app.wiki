- `android:navigationBarColor` in https://github.com/manabu-nakamura/app/blob/master/editor/src/main/res/values/themes.xml:
```xml
<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
    <item name="android:navigationBarColor">@android:color/transparent</item>
</style>
```
https://github.com/material-components/material-components-android/blob/master/docs/components/BottomSheet.md#handling-insets-and-fullscreen

- `android:windowLightNavigationBar` is not set in https://github.com/manabu-nakamura/app/blob/master/editor/src/main/res/values/themes.xml:
```xml
<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
<!--    <item name="android:windowLightNavigationBar">?isLightTheme</item>-->
</style>
```
Android 12L (32) and Android 15 (35)

<img src="https://github.com/manabu-nakamura/app/blob/master/docs/s5.png" width="20%"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png" width="20%">