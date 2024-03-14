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
