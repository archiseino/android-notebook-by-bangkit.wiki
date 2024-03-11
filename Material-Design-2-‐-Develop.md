## App Bars: Bottom
[Usage](#usage) | [Anatomy](#anatomy) | [Behavior](#behavior) | [Specs](#specs) | [Implementation](#implementation) | [Anatomy and Key Properties](#anatomy-and-key-properties)
### Usage
+ An Bottom App bar provide an access to `Bottom Navigation Drawer`. 
+ An Bottom App bar should be use for Screens with `two` to `five` actions. Also Bottom App bar can't be used if there's a `Bottom Navigation bar`

### Anatomy
+ Bottom app bar can have three different layouts based on the presence of the `FAB` and its position on the bar. These layouts indicates the number of actions that
1. **Centered FAB**
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/8aec07b1-03b8-4b40-ae68-57a846c05386" width="743px" alt="Centered FAB">
    <p>A minimum one and maximum two additional icons can be placed on the opposite side of the bar.</p>
</div>

2. **End FAB**
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/83c87baf-c129-4256-9dcc-efb57b21b2d2" width="743px" alt="End FAB">
    <p>Use a FAB on the Secondary Screen require a FAB and three / four additional screens.</p>
</div>

3. **No FAB**
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/19c4950f-fc49-4c7d-bf1d-73c7907ce46a" width="743px" alt="No FAB">
    <p>When no FAB is required, the app bar can accommodate a Navigation Menu and up to four additional screen</p>
</div>

+ When present, floating action buttons (FABs) are displayed on bottom app bars in one of two ways:
1. **Overlap:** The `FAB` at the higher elevation than the bottom app bar and has no effect on the bar's shape.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/48858113-0d9b-4197-8deb-3f48f100c028" width="743px" alt="Overlapping FAB">
    <p>Overlapping FAB</p>
</div>

2. **Inset:** The `FAB` is at the same elevation as the bottom app bar, and the `bar` shape transforms to let the `FAB` dock in a notch carved into the bottom bar.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/8a5bb6ba-596b-4620-8693-4c529520cb59" width="743px" alt="Inset FAB">
    <p>Inset FAB</p>
</div>

### Behavior  
+ An app bar can have multiple layout depends on the context of the screen. One example that on the Home Page we can use the `Centered FAB` app bar, then in the other screen we can use the `End FAB` layout.
+ Upon scrolling, the app bar can `appear` or `disappear`.
1. `Scrolling downward` hides the bottom app bar. If a FAB is present, it detaches from the bar and remains on screen.
2. `Scrolling upward` reveals the bottom app bar, and reattaches to a FAB if one is present.
<div align="center">
    <video width="630" src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/3f51887a-bbb5-46ec-a495-5fe590e96c40"></video>
</div>

+ To avoid obstruction, `snackbars` and `toast` should be animate in place vertically above a bottom app bar.
+ The same principle goes for keyboard, the `bottom` bar can be obstructed by other temporary surfaces (such as keyboard). 
+ If your app requires frequent `obstruction` of the bar. You should consider to use another component.

### Specs
+ Bottom App bars are `mobile-only` component and are not applicable for tablet / desktop use.
+ The `minimum` 1 and `maximum` 2 of actions are aligned each opposite of the bars.
<div style="display: block; margin: auto;" align="center">
    <h3>Center FAB</h3>
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/f34054a3-5458-4441-a012-a56c325eef82" width="743px" alt="Inset FAB">
</div>

<div style="display: block; margin: auto;" align="center">
    <h3>End FAB</h3>
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/92c7b0f3-bce9-4121-a1e9-f7a79268e33b" width="743px" alt="End FAB">
</div>

<div style="display: block; margin: auto;" align="center">
    <h3>No FAB</h3>
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/34334f7e-607b-484b-852e-77c3cfa64835" width="743px" alt="No FAB">
</div>

<div style="display: block; margin: auto;" align="center">
    <h3>Mobile Landscape</h3>
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/ccc8827e-3645-40bb-b2f3-4ae3d7bd0cdf" width="743px" alt="No FAB">
</div>
 
### Implementation
+ You should set a content description on `icons` so that screen readers like `TalkBack` are able to announce their purpose or action, if any.
+ For an overall content description of the bottom app bar, set an `android:contentDescription` or use the `setContentDescription` method on the BottomAppBar.
```xml
<menu>
    <item
         android:contentDescription="@string/content_description_one" />
</menu>
```

+ **Api and source code**
1. `CoordinatorLayout`: 
- [Class definition](https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout)
2. `BottomAppBar` : 
- [Class definition](https://developer.android.com/reference/com/google/android/material/bottomappbar/BottomAppBar)
- [Class source](https://github.com/material-components/material-components-android/tree/master/lib/java/com/google/android/material/bottomappbar/BottomAppBar.java)
3. `FloatingActionButton` :
- [Class definition](https://developer.android.com/reference/com/google/android/material/floatingactionbutton/FloatingActionButton)
- [Class source](https://github.com/material-components/material-components-android/tree/master/lib/java/com/google/android/material/floatingactionbutton/FloatingActionButton.java)
4. `BottomAppBarCutCornersTopEdge`:
- [Class source](https://github.com/material-components/material-components-android/tree/master/catalog/java/io/material/catalog/bottomappbar/BottomAppBarCutCornersTopEdge.java)

+ One example shows a bottom app bar with a navigation icon, an action icon, a FAB and overflow menu
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/531bf13d-0edc-4390-8a2f-b73d97e6fff7" width="743px" alt="FAB">
</div>

+ In the layout itself
```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    ...
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- Note: A RecyclerView can also be used -->
    <androidx.core.widget.NestedScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:paddingBottom="100dp"
        android:clipToPadding="false">

        <!-- Scrollable content -->

    </androidx.core.widget.NestedScrollView>

    <com.google.android.material.bottomappbar.BottomAppBar
        android:id="@+id/bottomAppBar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom"
        style="@style/Widget.MaterialComponents.BottomAppBar.Colored"
        app:navigationIcon="@drawable/ic_menu_24dp"
        app:menu="@menu/bottom_app_bar"
        />

    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:srcCompat="@drawable/ic_add_24dp"
        app:layout_anchor="@id/bottomAppBar"
        />

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

+ In `menu/bottom_app_bar.xml`:
```xml
<menu
      ...>

    <item
        android:id="@+id/search"
        android:icon="@drawable/ic_search_24dp"
        android:title="@string/search"
        android:contentDescription="@string/content_description_search"
        app:showAsAction="ifRoom"
        />

    <item
        android:id="@+id/more"
        android:title="@string/more"
        android:contentDescription="@string/content_description_more"
        app:showAsAction="never"
        />

</menu>
```

+ In `menu/navigation_icon` drawables:
```xml
<vector
    ...
    android:tint="?attr/colorControlNormal">
    ...
</vector>
```

+ In the code itself
```kotlin
bottomAppBar.setNavigationOnClickListener {
    // Handle navigation icon press
}

bottomAppBar.setOnMenuItemClickListener { menuItem ->
    when (menuItem.itemId) {
        R.id.search -> {
            // Handle search icon press
            true
        }
        R.id.more -> {
            // Handle more item (inside overflow menu) press
            true
        }
        else -> false
    }
}
```

+ **Applying scrolling behavior to the bottom app bar**
+ The following example shows the bottom app bar `hiding` upon scrolling the scrollable content down and `appearing` upon scrolling up.
```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    ...>

    ...

    <com.google.android.material.bottomappbar.BottomAppBar
        ...
        app:hideOnScroll="true"
        />

    ...

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

### Anatomy and Key Properties
+ A bottom app bar has a (1) `container` and an optional (2) `navigation` icon, optional (3) anchored `floating action button`, optional (4) `action items` and optional (5) `overflow menu`.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/44363e7a-9a7a-4584-861e-a598ed3c32fc" width="743px" alt="Anatomy Bottom App Bar">
</div>

+ **Container Attributes**

    | Element   | Attribute          | Related method(s)                      | Default value                    |
    |-----------|--------------------|----------------------------------------|----------------------------------|
    | Color     | app:backgroundTint | setBackgroundTint<br>getBackgroundTint | ?attr/colorSurface               |
    | Elevation | app:elevation      | setElevation                           | 8dp                              |
    | Height    | android:minHeight  | setMinimumHeight<br>getMinimumHeight   | 56dp (default) and 64dp (w600dp) |

+ **Navigation Icon Attributes**

    | Element | Attribute              | Related method(s)                      | Default value                               |
    |---------|------------------------|----------------------------------------|---------------------------------------------|
    | Icon    | app:navigationIcon     | setNavigationIcon<br>getNavigationIcon | null                                        |
    | Color   | app:navigationIconTint | setNavigationIconTint                  | ?attr/colorControlNormal (as Drawable tint) |

+ **FAB Attributes**

    | Element                      | Attribute                        | Related method(s)                                                  | Default value |
    |------------------------------|----------------------------------|--------------------------------------------------------------------|---------------|
    | Alignment mode               | app:fabAlignmentMode             | setFabAlignmentMode<br>getFabAlignmentMode                         | center        |
    | Animation mode               | app:fabAnimationMode             | setFabAnimationMode<br>getFabAnimationMode                         | scale         |
    | Cradle margin                | app:fabCradleMargin              | setFabCradleMargin<br>getFabCradleMargin                           | 5dp           |
    | Cradle rounded corner radius | app:fabCradleRoundedCornerRadius | setFabCradleRoundedCornerRadius<br>getFabCradleRoundedCornerRadius | 8dp           |
    | Cradle vertical offset       | app:fabCradleVerticalOffset      | setCradleVerticalOffset<br>getCradleVerticalOffset                 | 0dp           |

+ **Styles**

    | Element                                                                 | Style                                                 |
    |-------------------------------------------------------------------------|-------------------------------------------------------|
    | Default style                                                           | Widget.MaterialComponents.BottomAppBar                |
    | Primary background color style                                          | Widget.MaterialComponents.BottomAppBar.Colored        |
    | Primary (light theme) or surface (dark theme)<br>background color style | Widget.MaterialComponents.BottomAppBar.PrimarySurface |

### Theming Bottom App Bars
+ The following example shows a bottom app bar with Material Theming.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/8e0238b0-82e1-4635-becb-b16f2c225578" width="743px" alt="Theming Bottom App Bar">
</div>

+ Using the theme attributes in the `res/value/styles.xml` (themes all bottom `app bar`s and `FAB`s and affect other components:
```xml
<style name="Theme.App" parent="Theme.MaterialComponents.*">
    ...
    <item name="colorPrimary">@color/shrine_pink_100</item>
    <item name="colorOnPrimary">@color/shrine_pink_900</item>
    <item name="colorSecondary">@color/shrine_pink_50</item>
    <item name="colorOnSecondary">@color/shrine_pink_900</item>
    <item name="textAppearanceSubtitle1">@style/TextAppearance.App.Subtitle1</item>
    <item name="shapeAppearanceSmallComponent">@style/ShapeAppearance.App.SmallComponent</item>
</style>

<style name="TextAppearance.App.Subtitle1" parent="TextAppearance.MaterialComponents.Subtitle1">
    <item name="fontFamily">@font/rubik</item>
    <item name="android:fontFamily">@font/rubik</item>
</style>

<style name="ShapeAppearance.App.SmallComponent" parent="ShapeAppearance.MaterialComponents.SmallComponent">
    <item name="cornerFamily">cut</item>
    <item name="cornerSize">4dp</item>
</style>
```

+ or using default style theme attributes, styles and theme overlays (themes all bottom app bars and FABs but does not affect other components):
```xml
<style name="Theme.App" parent="Theme.MaterialComponents.*">
    ...
    <item name="bottomAppBarStyle">@style/Widget.App.BottomAppBar</item>
    <item name="floatingActionButtonStyle">@style/Widget.App.FloatingActionButton</item>
</style>

<style name="Widget.App.BottomAppBar" parent="Widget.MaterialComponents.BottomAppBar.Colored">
    <item name="materialThemeOverlay">@style/ThemeOverlay.App.BottomAppBar</item>
</style>

<style name="Widget.App.FloatingActionButton" parent="Widget.MaterialComponents.FloatingActionButton">
    <item name="materialThemeOverlay">@style/ThemeOverlay.App.FloatingActionButton</item>
</style>

<style name="ThemeOverlay.App.BottomAppBar" parent="">
    <item name="colorPrimary">@color/shrine_pink_100</item>
    <item name="colorOnPrimary">@color/shrine_pink_900</item>
    <item name="textAppearanceSubtitle1">@style/TextAppearance.App.Subtitle1</item>
</style>

<style name="ThemeOverlay.App.FloatingActionButton" parent="">
    <item name="colorSecondary">@color/shrine_pink_50</item>
    <item name="colorOnSecondary">@color/shrine_pink_900</item>
    <item name="shapeAppearanceSmallComponent">@style/ShapeAppearance.App.SmallComponent</item>
</style>
```

+ Or using the sytles in the layout(affects only this bottom app bar and FAB)
```xml
<com.google.android.material.bottomappbar.BottomAppBar
    ...
    style="@style/Widget.App.BottomAppBar"
    />

<com.google.android.material.floatingactionbutton.FloatingActionButton
    ...
    style="@style/Widget.App.FloatingActionButton"
    />
```

+ Or in code:
```kotlin
val topEdge = BottomAppBarCutCornersTopEdge(
    bottomAppBar.fabCradleMargin,
    bottomAppBar.fabCradleRoundedCornerRadius,
    bottomAppBar.cradleVerticalOffset
)
val background = bottomAppBar.background as MaterialShapeDrawable
background.shapeAppearanceModel = background.shapeAppearanceModel.toBuilder().setTopEdge(topEdge).build()
```

