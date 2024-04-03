## Note:
+ This was a part of Develop series of Material Design, I only take the most important part from this as the source code are on this 
[Github](https://github.com/archiseino/android-notebook-by-bangkit/tree/main/app/src/main/java/com/example/shrine)

[MDC-103](#theming-with-colors-,-elevation-and-type) | [MDC-104](#material-advanced-components)

### Theming with Colors, Elevation and Type
+ The Material Theme Editor has organized them into shades labelled numerically, including labels 50, 100, 200 up to 900 of each color. For this case, we're going to use the following pattern and applied that based on the Material Design  Guidelines
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/5c31fcda-4c47-495b-b68a-e803107734f6" width="743px" alt="Color Palate">
</div>

+ For styling the text fields, we can use the the `Widget` parent for change the styling on some particular material component
```xml
<style name="Widget.Shrine.TextInputLayout" parent="Widget.MaterialComponents.TextInputLayout.OutlinedBox">
   <item name="hintTextAppearance">@style/TextAppearance.Shrine.TextInputLayout.HintText</item>
   <item name="hintTextColor">@color/textColorPrimary</item>
   <item name="android:paddingBottom">8dp</item>
   <item name="boxStrokeColor">@color/textInputOutlineColor</item>
</style>

<style name="TextAppearance.Shrine.TextInputLayout.HintText" parent="TextAppearance.MaterialComponents.Subtitle2">
   <item name="android:textColor">?attr/textColorPrimary</item>
</style>
``` 

+ For styling the button itself, we can use the `Widget` for the button also
```xml
<style name="Widget.Shrine.Button" parent="Widget.MaterialComponents.Button">
   <item name="android:textColor">?android:attr/textColorPrimary</item>
   <item name="backgroundTint">?attr/colorPrimaryDark</item>
</style>

<style name="Widget.Shrine.Button.TextButton" parent="Widget.MaterialComponents.Button.TextButton">
   <item name="android:textColor">?android:attr/textColorPrimary</item>
</style>
```

+ Make sure your color palette starting from two colors (primary and secondary colors) with `dark` and `light` variation.
+ Also make sure to `text-to-background` contrast is at an `accessible ratio` (3:1 for larger type 4.5:1 for small)

+ For the elevation itself, all `Material Design` surfaces and components have [elevation](https://m2.material.io/design/environment/elevation.html) values.

### Material Advanced Components
+ A component in the Material Design system performs a set of predefined tasks and has certain characteristics, like a button. However, a button is more than just a way for a user to perform an action, it's also a visual expression of shape, size, and color that lets the user know that it's interactive, and that something will happen upon touch or click.
+ You can create such a cool views like `Backdrop` that aren't found in the Material Design guidelines and enhance the quality of the user experience using the traditional code.
+ You can add the Backdrop menu using the by including the `shr_backdrop.xml` within the layout directory into the linear layout to create the menu-like backdrop.
+ You also can make the `shape` by changing the code of the `NestedScrollView` programmatically. 
```xml
<androidx.core.widget.NestedScrollView
   android:id="@+id/product_grid"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   android:layout_marginTop="56dp"
   android:background="@color/productGridBackgroundColor"
   android:elevation="8dp"
   app:layout_behavior="@string/appbar_scrolling_view_behavior">
```
```kotlin
// Set cut corner background for API 23+
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
       view.product_grid.background = context?.getDrawable(R.drawable.shr_product_grid_background_shape)
}
```
+ Lastly you can add the motion within your app by creating a Custom Class `NavigationIconClickListener` for handling the custom views. We're going to learn about animation later in the Next Material Design