## App Bars : Top
[Anatomy](#anatomy) | [Behavior](#behavior) | [Contextual Action Bar](#contextual-action-bar) | [Implementation](#implementation)

### Anatomy
+ The top app bar provides content and actions related to the current screen. 
+ It's used for branding, screen titles for `branding`, `screen titles`, `navigation`, and actions.
+ The recommended placement of elements in a top app bar for `left`-to-`right` is.
1. Place navigation on the far left.
2. Place any titles to the right of navigation.
3. Place contextual actions to the right of navigation.
4. Place an overflow menu (if used) to the far right.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/40e37fb1-3ed7-4836-bbee-c61b32db0623" width="743px" alt="Top App Bar">
    <p>1. Container; 2. Navigation icon (optional); 3. Title (optional); 4. Action bar (optional); 5. Overflow menu (optional)</p>
</div>
 
### Navigation icon (optional)
+ A navigation icon is optional. When it appears in an app bar, it's aligned on the left of the bar.
+ Normally this take such as `menu icon` which opens a navigation drawer, An `up arrow`, which navigates upward an app's hierarchy`, and lastly `back arrow`.

### Title (optional)
+ The app bar title can be used to describe, such as the `screen` a user is currently on, the section the user is currently in, and the app being used.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/92d77bb2-b762-4d55-be90-e09f40a016d8" width="743px" alt="Title Top App Bar">
    <p>If title text is long, use a prominent app bar and wrap the title to two lines.</p>
</div>

### Behavior 
+ Upon scrolling, the top app bar can remain in place, or transform in the following ways:
1. Scrolling upward hides the top app bar
2. Scrolling downward reveals the top app bar
<div align="center">
    <video width="630" src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/e20bd093-898e-4115-b75d-7f4d4fc03bd6"></video>
</div>

+ The top app bars also can be positioned at the same elevation as content. Upon scroll, they increase elevation and let content scroll behind them.
<div align="center">
    <video width="630" src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/fb70c696-d491-4a1c-a04b-b46000ced528"></video>
</div>

+ When scrolling up, prominent to app bars using imagery can transform into normal top app bars. They should not return to prominent mode until the user scrolls back to the top of the page.

<div align="center">
    <video width="630" src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/2605383d-7e24-4153-baf9-119ba82d6870"></video>
</div>

### Contextual Action Bar
+ A `top app bar` can transform into a `Contextual action bar` to provide contextual actions to selected item.
+ When a top app bar transform into a contextual action bar, the following changes occur:
1. The bar color changes
2. Navigation icon replaced with a close icon
3. Top app bar title text converts to context
4. Top app bar actions are replaced with contextual actions
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/559109bb-260e-4f49-812d-7977898c7224" width="743px" alt="Title Top App Bar">
    <p>Anatomy of Contextual Action Bar</p>
</div>

### Implementation
+ Android's top app bar component APIs provide support for the navigation icon, action items, overflow menu and more for informing the user as to what each action performs. While optional, their use is strongly encouraged.

### Regular Top App Bar
+ Api and Source Code
1. **CoordinatorLayout**
[Class definition](https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout)
2. **AppBarLayout**
[Class definition](https://developer.android.com/reference/com/google/android/material/appbar/AppBarLayout)
[Class source](https://github.com/material-components/material-components-android/tree/master/lib/java/com/google/android/material/appbar/AppBarLayout.java)
3. **MaterialToolbar**
[Class definition](https://developer.android.com/reference/com/google/android/material/appbar/MaterialToolbar)
[Class source](https://github.com/material-components/material-components-android/tree/master/lib/java/com/google/android/material/appbar/MaterialToolbar.java)
4. **CollapsingToolbarLayout**
[Class definition](https://developer.android.com/reference/com/google/android/material/appbar/CollapsingToolbarLayout)
[Class source](https://github.com/material-components/material-components-android/tree/master/lib/java/com/google/android/material/appbar/CollapsingToolbarLayout.java)

+ The following example shows an app with a page title, a navigation icon, two action icons and an  overflow menu.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/78de110a-d4a8-43aa-86ed-7b18435037f2" width="743px" alt="Regular Context Bar">
</div>
```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    ...
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <com.google.android.material.appbar.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <com.google.android.material.appbar.MaterialToolbar
            android:id="@+id/topAppBar"
            android:layout_width="match_parent"
            android:layout_height="?attr/actionBarSize"
            app:title="@string/page_title"
            app:menu="@menu/top_app_bar"
            app:navigationIcon="@drawable/ic_menu_24dp"
            style="@style/Widget.MaterialComponents.Toolbar.Primary"
            />

    </com.google.android.material.appbar.AppBarLayout>

    <!-- Note: A RecyclerView can also be used -->
    <androidx.core.widget.NestedScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_behavior="@string/appbar_scrolling_view_behavior">

        <!-- Scrollable content -->

    </androidx.core.widget.NestedScrollView>

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```
+ In the `@menu/top_app_bar.xml`
```xml
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <item
        android:id="@+id/favorite"
        android:icon="@drawable/ic_favorite_24dp"
        android:title="@string/favorite"
        android:contentDescription="@string/content_description_favorite"
        app:showAsAction="ifRoom" />

    <item
        android:id="@+id/search"
        android:icon="@drawable/ic_search_24dp"
        android:title="@string/search"
        android:contentDescription="@string/content_description_search"
        app:showAsAction="ifRoom" />

    <item
        android:id="@+id/more"
        android:title="@string/more"
        android:contentDescription="@string/content_description_more"
        app:showAsAction="never" />

</menu>
```
+ Note that in order for it to work, you need to be using a `Theme.MaterialComponents.*` theme containing the `NoActionBar` segment (such as the `Theme.MaterialComponents.Light.No.ActionBar). 
+ If not, an action bar will be added to the current Activity window.
+ The following example shows the top app bar positioned at the same elevation as content. Upon scroll, it increases elevation and lets content scroll behind it.
```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    ...>

    <com.google.android.material.appbar.AppBarLayout
        ...
        app:liftOnScroll="true">

        <com.google.android.material.appbar.MaterialToolbar
            ...
            />

    </com.google.android.material.appbar.AppBarLayout>

    ...

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```
+ This shows the top app bar disappearing upon scrolling up and appearing upon scrolling down.
```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    ...>

    <com.google.android.material.appbar.AppBarLayout
        ...>

        <com.google.android.material.appbar.MaterialToolbar
            ...
            app:layout_scrollFlags="scroll|enterAlways|snap"
            />

    </com.google.android.material.appbar.AppBarLayout>

    ...

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```


