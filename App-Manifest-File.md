+ The manifest file describes essential information about your app to the Android build tools, the Android operating system, and Google Play.
+ The manifest file is required to declare the following: 
	-   The components of the app, including all activities, services, broadcast receivers, and content providers. Each component must define basic properties, such as the name of its Kotlin or Java class. It can also declare capabilities, such as which device configurations it can handle, and intent filters that describe how the component can be started.  [Read more about app components](https://developer.android.com/guide/topics/manifest/manifest-intro#components)  in a following section.
	-   The permissions that the app needs in order to access protected parts of the system or other apps. It also declares any permissions that other apps must have if they want to access content from this app.  [Read more about permissions](https://developer.android.com/guide/topics/manifest/manifest-intro#perms)  in a following section.
	-   The hardware and software features the app requires, which affects which devices can install the app from Google Play.  [Read more about device compatibility](https://developer.android.com/guide/topics/manifest/manifest-intro#compatibility)  in a following section.

+ App activities, services and broadcast receivers are activated by [Intent](https://developer.android.com/reference/android/content/Intent). 
+ An app component can have any number of intent filters (define with the `<intent-filter>` element ), each one describing a different capability of that component. For more information, see the  [Intents and Intent Filters](https://developer.android.com/guide/components/intents-filters)  document.
+ You also want to consider put the request permission under the `manifest` file to access sensitive user data, such as contacts and SMS, or certain system features, such as the camera and the internet access.
+ Beginning with Android 6.0 (API level 23), the user can approve or reject some app permissions at runtime. But no matter which Android version your app supports, you must declare all permission requests with a  `[<uses-permission>](https://developer.android.com/guide/topics/manifest/uses-permission-element)`  element in the manifest. If the permission is granted, the app is able to use the protected features. If not, its attempts to access those features fail.
+ You can also protect its component with permission as listed in the [android.Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)
+ A new permission is declared with the  [< permission > ](https://developer.android.com/guide/topics/manifest/permission-element)  element.
+ The  [`<uses-feature>`](https://developer.android.com/guide/topics/manifest/uses-feature-element)  element lets you declare hardware and software features your app needs. For example, if your app can't achieve basic functionality on a device without a compass sensor, you can declare the compass sensor as required with the following manifest tag:
	```xml
	<manifest ... >  
		<uses-feature android:name="android.hardware.sensor.compass" 
		android:required="true"  /> 
		...
	</manifest>
	```
+ Lastly, the `<uses-sdk>` tags allows you to indicate the minimum version of the app which are compatible.
+ For more information about the  `build.gradle`  file, read about  [how to configure your build](https://developer.android.com/studio/build).
+ To learn more about how to declare your app's support for different devices, see the  [Device compatibility overview](https://developer.android.com/guide/practices/compatibility).

+ Here's the Manifest [element reference](https://developer.android.com/guide/topics/manifest/manifest-intro#reference) 

### < action >
---
+ tag that are contain in the `<intent-filter>`. An [< intent-filter>](https://developer.android.com/guide/topics/manifest/intent-filter-element) element must contain one or more `<action>` elements
	```xml
	<action 
	android:name="_string_"/>
	```
+ It consist of `android:name` attribute. Some standard actions are defined in the [Intent](https://developer.android.com/reference/android/content/Intent#ACTION_CHOOSER) class as `ACTION__string_` constants.

+ Well, the rest you can read on the docs mentioned earlier.
