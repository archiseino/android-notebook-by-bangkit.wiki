## App Resources [Ref](https://developer.android.com/guide/topics/resources/providing-resources)
+ Always externalize `app resources` such as `images` and `string` from your code (don't do the hard code).
+ Also provide alternative resources for specific device configurations by grouping them in specially named resource directories (`Qualifier`)
+ To specify alternative resources for support alternative drawable resources. You can make some `Qualifier` inside the `res/` named in the form `<resources_name>-<qualifer>` where the `qualifier` is the name that specified in the individual configuration (Its define in a table below this [Link](https://developer.android.com/guide/topics/resources/providing-resources#table2)
+ For some rule for about the Qualifier naming rules, you can use the `dash`(-) to represent the single set of resources. and it must follow the general order based on the table in the previous link.
+ There are many methods that accepts a resource ID parameter and you can retrieve the instance of `Resources` with `Context.getResources()`
	```kotlin
	// Load a background for the current screen from a drawable resource.  
	window.setBackgroundDrawableResource(**R.drawable.my_background_image**)  
	  
	// Set the Activity title by getting a string from the Resources object, because  
	//  this method requires a CharSequence rather than a resource ID.  
	window.setTitle(resources.getText(**R.string.main_title**))  
	  
	// Load a custom layout for the current screen.  
	setContentView(**R.layout.main_screen**)  
	  
	// Set a slide in animation by getting an Animation from the Resources object.  
	flipper.setInAnimation(AnimationUtils.loadAnimation(this,  **R.anim.hyperspace_in**))  
	  
	// Set the text on a TextView object using a resource ID.  
	val msgTextView = findViewById(**R.id.msg**)  as  TextView  
	msgTextView.setText(**R.string.hello_message**)
	```
+ To create an alias to an existing layout, use the `<include>` element, wrapped in a `<merge>`
	```xml
	<?xml version="1.0" encoding="utf-8"?>  
	<merge>  
		<include  layout="@layout/main_ltr"/>  
	</merge>
	```
+ Referencing style attribute lets you to customize the look of the UI elements based on the currently applied theme, instead f supplying a hardcoded value, by using the `?` value.	
+ Remember that how the Android find the best-match for resources are by the process of elimination based on the precedence on the table.
+ **Note:**  The  _precedence_  of the qualifier (in  [table 2](https://developer.android.com/guide/topics/resources/providing-resources#table2)) is more important than the number of qualifiers that exactly match the device. In the preceding example, at step four the last choice on the list includes three qualifiers that exactly match the device (orientation, touchscreen type, and input method), while  `drawable-en`  has only one parameter that matches (language). However, language has a higher precedence than these other qualifiers, so  `drawable-port-notouch-12key`  is eliminated.