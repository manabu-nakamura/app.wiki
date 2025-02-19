> [!CAUTION]
> https://issuetracker.google.com/issues/295296005
> 
> https://developer.android.com/about/versions/15/behavior-changes-15

https://github.com/manabu-nakamura/app/blob/master/editor/src/main/java/com/github/manabu_nakamura/editor/MainActivity.java:
- edge-to-edge
```java
EdgeToEdge.enable(this);
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    getWindow().setNavigationBarContrastEnforced(false);
}
```
`getWindow().setNavigationBarContrastEnforced(false)` and not:

<img src="https://github.com/manabu-nakamura/app/blob/master/docs/s1.png" width="20%"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s10.png" width="20%">

https://github.com/manabu-nakamura/app/blob/master/editor/src/main/res/values/themes.xml:
- `android:enforceNavigationBarContrast`
```xml
<style name="Theme.App" parent="Theme.Material3.DynamicColors.DayNight.NoActionBar">
    <item name="bottomSheetDialogTheme">@style/ThemeOverlay.App.BottomSheetDialog</item>
    <item name="android:enforceNavigationBarContrast">false</item>
</style>

<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
    <item name="android:navigationBarColor">@android:color/transparent</item>
</style>
```
`android:enforceNavigationBarContrast` is `false` and not:

<img src="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png" width="20%"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s9.png" width="20%">

- `paddingBottomSystemWindowInsets`
```xml
<style name="Theme.App" parent="Theme.Material3.DynamicColors.DayNight.NoActionBar">
    <item name="bottomSheetDialogTheme">@style/ThemeOverlay.App.BottomSheetDialog</item>
    <item name="android:enforceNavigationBarContrast">false</item>
</style>

<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
    <item name="bottomSheetStyle">@style/Widget.App.BottomSheet.Modal</item>
</style>

<style name="Widget.App.BottomSheet.Modal" parent="Widget.Material3.BottomSheet.Modal">
    <item name="paddingBottomSystemWindowInsets">false</item>
</style>
```
`paddingBottomSystemWindowInsets` is `false` and not:

<img src="https://github.com/manabu-nakamura/app/blob/master/docs/s5.png" width="20%"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s6.png" width="20%">

- `android:navigationBarColor`
```xml
<style name="Theme.App" parent="Theme.Material3.DynamicColors.DayNight.NoActionBar">
    <item name="bottomSheetDialogTheme">@style/ThemeOverlay.App.BottomSheetDialog</item>
</style>

<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
    <item name="android:navigationBarColor">@android:color/transparent</item>
</style>
```
`android:navigationBarColor` is `@android:color/transparent` and not:

<img src="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png" width="20%"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s7.png" width="20%">

https://github.com/material-components/material-components-android/blob/master/docs/components/BottomSheet.md#handling-insets-and-fullscreen

- `android:windowLightNavigationBar`
```xml
<style name="Theme.App" parent="Theme.Material3.DynamicColors.DayNight.NoActionBar">
    <item name="bottomSheetDialogTheme">@style/ThemeOverlay.App.BottomSheetDialog</item>
    <item name="android:enforceNavigationBarContrast">false</item>
</style>

<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
    <item name="android:windowLightNavigationBar">?isLightTheme</item>
</style>
```
`android:windowLightNavigationBar` is `?isLightTheme` and not:

<img src="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png" width="20%"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s8.png" width="20%">