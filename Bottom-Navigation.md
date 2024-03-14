## Bottom Navigation
[Implementation](#implementation)

### Implementation
+ A typical layout would look something like 
```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">
  ...
  <com.google.android.material.bottomnavigation.BottomNavigationView
      android:id="@+id/bottom_navigation"
      android:layout_width="match_parent"
      android:layout_height="wrap_content"
      app:menu="@menu/bottom_navigation_menu" />

</LinearLayout>
```
+ The `@menu/bottom_navigation_menu` resource should point to a file named `bottom_navigation_menu.xml` inside a `menu` resource directory:
```xml
<menu xmlns:android="http://schemas.android.com/apk/res/android">
  <item
      android:id="@+id/page_1"
      android:enabled="true"
      android:icon="@drawable/icon_1"
      android:title="@string/text_label_1"/>
  <item
      android:id="@+id/page_2"
      android:enabled="true"
      android:icon="@drawable/icon_2"
      android:title="@string/text_label_2"/>
</menu>
```
+ Remember that, as the thumb of rule that `BottomNavigatoinView` u probably will to use between 2-4 icon.

### Making bottom navigation accessible
+ You should set an `android:title` for each of your `menu` item so that screen readers like `TalkBack` can properly announce what each navigation item represents.
```xml
<menu xmlns:android="http://schemas.android.com/apk/res/android">
  <item
      ...
      android:title="@string/text_label"/>
  ...
</menu>
```

<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/7dcb8dec-c1ab-469e-bc59-4ff1a4ad2714" width="743px" alt="Badge in Bottom Navigation View">
</div>

+ For adding badges, first we need to initialize and show a `BadgeDrawable` associated with the `menuItemId`, subsequent calls to this method will reuse the existing `BadgeDrawable`. You probably would like to use some viewModel to dynamically change the value of the number.
```kotlin
var badge = bottomNavigation.getOrCreateBadge(menuItemId).apply {
   isVisible = true
   number = 100
}
```
+ As a best practice if you need to temporarily hide the badge (until the next notification is received), change the visibility of `BadgeDrawable`.
```kotlin
val badgeDrawable = bottomNavigation.getBadge(menuItemId)
    if (badgeDrawable != null) {
        badgeDrawable.isVisible = false
        badgeDrawable.clearNumber()
    }
```
+ Lastly to remove any `BadgeDrawable` that are no longer needed:
```kotlin
bottomNavigation.removeBadge(menuItemId)
```

### Anatomy and Key Properties
+ **Container Attributes**

    | Element   | Attribute          | Related methods | Default value      |
    |-----------|--------------------|-----------------|--------------------|
    | Color     | app:backgroundTint | N/A             | ?attr/colorSurface |
    | Elevation | app:elevation      | setElevation    | 8dp                |

+ **Styles**

    | Element                    | Style                                                         | Container color                                                    | Icon/Text label color (inactive)                                                      | Icon/Text label color (active)                                       |
    |----------------------------|---------------------------------------------------------------|--------------------------------------------------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------------------|
    | Default style              | Widget.MaterialComponents.BottomNavigationView                | ?attr/colorSurface                                                 | ?attr/colorOnSurface at 60%                                                           | ?attr/colorPrimary                                                   |
    | Colored style              | Widget.MaterialComponents.BottomNavigationView.Colored        | ?attr/colorPrimary                                                 | ?attr/colorOnPrimary at 60%                                                           | ?attr/colorOnPrimary                                                 |
    | Dark theme supported style | Widget.MaterialComponents.BottomNavigationView.PrimarySurface | ?attr/colorPrimary in light theme ?attr/colorSurface in dark theme | ?attr/colorOnPrimary at 60% in light theme ?attr/colorOnSurface at 60% in light theme | ?attr/colorOnPrimary in light theme ?attr/colorPrimary in dark theme |

+ The default style theme attribute is: `?attr/bottomNavigationStyle`

### Theming a Bottom Navigation Bar
+ Bottom navigation supports `Material Theming` and can be customized in terms of color and typography.
+ **API and Source Code**
1. **BottomNavigationView**
[Class description](https://developer.android.com/reference/com/google/android/material/bottomnavigation/BottomNavigationView)
[Class source](https://github.com/material-components/material-components-android/tree/master/lib/java/com/google/android/material/bottomnavigation/BottomNavigationView.java)

+ Implementing the bottom navigation theming. We can use the theme attributes and a style in `res/values/styles.xml` (themes all bottom navigation bars and affects other components).
```xml
<style name="Theme.App" parent="Theme.MaterialComponents.*">
    ...
    <item name="bottomNavigationStyle">@style/Widget.MaterialComponents.BottomNavigationView.Colored</item>
    <item name="colorPrimary">@color/shrine_pink_100</item>
    <item name="colorOnPrimary">@color/shrine_pink_900</item>
</style>
```
+ Or using a default style theme attribute, styles, and a theme overlay (themes all bottom navigation bars but does not affect other components):
```xml
<style name="Theme.App" parent="Theme.MaterialComponents.*">
    ...
    <item name="bottomNavigationStyle">@style/Widget.App.BottomNavigationView</item>
</style>

<style name="Widget.App.BottomNavigationView" parent="Widget.MaterialComponents.BottomNavigationView.Colored">
    <item name="materialThemeOverlay">@style/ThemeOverlay.App.BottomNavigationView</item>
</style>

<style name="ThemeOverlay.App.BottomNavigationView" parent="">
    <item name="colorPrimary">@color/shrine_pink_100</item>
    <item name="colorOnPrimary">@color/shrine_pink_900</item>
</style>
```
+ Or using the style in the layout (affects only this specific bottom navigation bar):
```xml
<com.google.android.material.bottomnavigation.BottomNavigationView
    ...
    style="@style/Widget.App.BottomNavigationView"
/>
```