## Dividers

[Implementation](#implementation)

### Implementation
+ Using `MaterialDivider` View
[Class definition](https://developer.android.com/reference/com/google/android/material/divider/MaterialDivider)
[Class source](https://github.com/material-components/material-components-android/tree/master/lib/java/com/google/android/material/divider/MaterialDivider.java)

+ MaterialDivider is a view that can be used in layouts to separate content into clear groups
+ Note: Make sure to set android:layout_height="wrap_content" on the MaterialDivider to ensure that the correct size is set for the divider.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/0b56dda6-70c0-4c09-8289-97e3bf2d11e1" width="743px" alt="Divider">
</div>
```xml
<com.google.android.material.divider.MaterialDivider
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

+ The `MaterialDividerItemDecoration` is the a `RecyclerView.ItemDecoration`, similar to a `DividerItemDecoration`, that can be used as a divider between items of a `LinearLayoutManager`. It supports both horizontal and vertical orientation.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/7e9426d0-d4ff-459f-ad08-6acc86806597" width="743px" alt="DividerItemDecoration">
</div>
```kotlin
val divider = MaterialDividerItemDecoration(context!!, LinearLayoutManager.VERTICAL /*or LinearLayoutManager.HORIZONTAL*/)
recyclerView.addItemDecoration(divider)
```
+ Bye default, dividers will be full-bleed. To achieve that the look of an inset or middle divider.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/69e97d8a-15ad-4e25-aeef-28cbe7504104" width="743px" alt="DividerItemDecoration">
</div>

+ Or in code
```kotlin
divider.setDiviverInsetStart(insetStart)
divider.setDividerInsetEnd(insetEnd)
```


