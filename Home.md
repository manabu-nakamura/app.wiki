> [!CAUTION]
> https://developer.android.com/about/versions/15/behavior-changes-15

https://github.com/manabu-nakamura/app/blob/master/editor/src/main/res/values/themes.xml:
- `paddingBottomSystemWindowInsets` is `false`
```xml
<style name="Theme.App" parent="Theme.Material3.DynamicColors.DayNight.NoActionBar">
    <item name="bottomSheetDialogTheme">@style/ThemeOverlay.App.BottomSheetDialog</item>
</style>

<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
    <item name="bottomSheetStyle">@style/Widget.App.BottomSheet.Modal</item>
</style>

<style name="Widget.App.BottomSheet.Modal" parent="Widget.Material3.BottomSheet.Modal">
    <item name="paddingBottomSystemWindowInsets">false</item>
</style>
```
`paddingBottomSystemWindowInsets` is `false` and `true`:

<img src="https://github.com/manabu-nakamura/app/blob/master/docs/s5.png" width="20%"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s6.png" width="20%">

- `android:navigationBarColor` is `@android:color/transparent`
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

- `android:windowLightNavigationBar` is `?isLightTheme`
```xml
<style name="Theme.App" parent="Theme.Material3.DynamicColors.DayNight.NoActionBar">
    <item name="bottomSheetDialogTheme">@style/ThemeOverlay.App.BottomSheetDialog</item>
</style>

<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
    <item name="android:windowLightNavigationBar">?isLightTheme</item>
</style>
```
`android:windowLightNavigationBar` is `?isLightTheme` and not:

<img src="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png" width="20%"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s8.png" width="20%">