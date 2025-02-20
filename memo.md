> [!CAUTION]
> The screenshots were taken on Android Emulator (Android 13).
>
> https://issuetracker.google.com/issues/295296005
> 
> https://developer.android.com/about/versions/15/behavior-changes-15

🟥https://github.com/manabu-nakamura/app/blob/master/editor/src/main/java/com/github/manabu_nakamura/editor/MainActivity.java:
- edge-to-edge
```java
EdgeToEdge.enable(this);
```
<a href="https://github.com/manabu-nakamura/app/blob/master/docs/s11.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s11.png" width="20%"></a>-><a href="https://github.com/manabu-nakamura/app/blob/master/docs/s10.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s10.png" width="20%"></a>

x->`EdgeToEdge.enable(this)`
- edge-to-edge
```java
EdgeToEdge.enable(this);
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    getWindow().setNavigationBarContrastEnforced(false);
}
```
<a href="https://github.com/manabu-nakamura/app/blob/master/docs/s11.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s11.png" width="20%"></a>-><a href="https://github.com/manabu-nakamura/app/blob/master/docs/s10.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s10.png" width="20%"></a>-><a href="https://github.com/manabu-nakamura/app/blob/master/docs/s1.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s1.png" width="20%"></a>

x->`EdgeToEdge.enable(this)`->`getWindow().setNavigationBarContrastEnforced(false)`

https://issuetracker.google.com/issues/326356902

🟥https://github.com/manabu-nakamura/app/blob/master/editor/src/main/res/values/themes.xml:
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
<a href="https://github.com/manabu-nakamura/app/blob/master/docs/s9.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s9.png" width="20%"></a>-><a href="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png" width="20%"></a>

x->`<item name="android:enforceNavigationBarContrast">false</item>`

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
<a href="https://github.com/manabu-nakamura/app/blob/master/docs/s6.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s6.png" width="20%"></a>-><a href="https://github.com/manabu-nakamura/app/blob/master/docs/s5.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s5.png" width="20%"></a>

x->`<item name="paddingBottomSystemWindowInsets">false</item>`

- `android:navigationBarColor`
```xml
<style name="Theme.App" parent="Theme.Material3.DynamicColors.DayNight.NoActionBar">
    <item name="bottomSheetDialogTheme">@style/ThemeOverlay.App.BottomSheetDialog</item>
</style>

<style name="ThemeOverlay.App.BottomSheetDialog" parent="ThemeOverlay.Material3.BottomSheetDialog">
    <item name="android:navigationBarColor">@android:color/transparent</item>
</style>
```
<a href="https://github.com/manabu-nakamura/app/blob/master/docs/s7.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s7.png" width="20%"></a>-><a href="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png" width="20%"></a>

x->`<item name="android:navigationBarColor">@android:color/transparent</item>`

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
<a href="https://github.com/manabu-nakamura/app/blob/master/docs/s8.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s8.png" width="20%"></a>-><a href="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png"><img src="https://github.com/manabu-nakamura/app/blob/master/docs/s2.png" width="20%"></a>

x->`<item name="android:windowLightNavigationBar">?isLightTheme</item>`