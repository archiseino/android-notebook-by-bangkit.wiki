## Intent and Intent Filters
[Intent Types](#intent-types) | [Building an Intent](#building-an-intent) | [Example of Explicit Intent](#example-of-explicit-intent) | [Forcing an App Chooser](#forcing-an-app-chooser) | [Receiving an Implicit Intent](#receiving-an-implicit-intent) | [Intent Resolution](#intent-resolution)

+ An `Intent` is a messaging objects that you can use to request an action from another `app component`. Although intents facilitate communication between components in several ways.
+ There are `three` fundamental` use cases:
1. **Starting an Activity**
    + An `Activity` represent a single `screen` in an app. You can start a new instance of `Activity` by passing an `Intent` to [startActivity()](https://developer.android.com/reference/android/content/Context#startActivity(android.content.Intent). The `Intent` describes the activity to start and carries any necessary data.
2. **Starting a Service**
    + A `Service` is a component that performs operation in the background without a user interface. For Android 5.0 (API level 21) and later, you can start a service with [JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler)
3. **Delivering a Broadcast**
    + A `Broadcast` is a message that any app can receive. The system delivers various broadcast for system events, such as when the system boots up or the device start charging. You can deliver a broadcast to other apps by passing an `Intent` to [sendBroadCast](https://developer.android.com/reference/android/content/Context#sendBroadcast(android.content.Intent)

### Intent Types
+ `Explicit Intent`: Specify which component of which application will satisfy the intent, by specifying a full `ComponentName`.
+ You'll typically use an explicit intent to start a component in your app, because you know that the class name of the activity or service you want to start. 
+ For example, you might start a new activity within your app in response to a user action, or start a service to download a file in the background.
+ `Implicit Intent` do not name a specific component, but instead declare a general action to perform, which allows a component from another app to handle it.
+ For example, if you want to show the user a location on a map, you can use the `implicit intent` to request to that another capable app show a specified location on a map.
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/1a455b6c-d44e-4bf0-83d5-20b8955b5764" width="743px" alt="How does the intent work">
    <p>How does an intent is used when starting an activity</p>
</div>

+ When you use an implicit intent, the `Android` system finds the appropriate component to start by comparing the `intent-filters` declared in the [manifest file](https://developer.android.com/guide/topics/manifest/manifest-intro) of other apps on the device. If the intent matches an intent filter, the system starts that component and deliver it the `Intent` object.
+ If multiple `intent filter` are compatible, the system displays a dialog so the user can pick which app to use.

+ An `intent-filter` is an expression in app's manifest file that specifies the type of intents that the component would like to receive.
+ For instance, by declaring an intent filter for an activity, you make it possible for other apps to directly start your activity with a certain kind of intent.
+ Likewise, if you don't declare any `intent-filters` for an activity, then it can be started only with an explicit intent.

### Building an Intent
+ An `Intent` objects carries information that the Android system uses to determine which components to start (such as the exact component name or component category that should receive the intent).
+ Plus information that thee recipient component uses in order to properly perform the action (such as the action to take and the data to act upon)
+ The primary information contain in the `Intent` is the  following
1. **Component Name**
    + The name of the component to start. This is `optional`, but it's the critical piece of information that makes an intent `explicit`.
    + Without a `component name`, the intent is `implicit` and the system decides which component should receive the intent based on the other information (such as the `action`, `data`, and `category`)
    + Basically if you need to start a specific component in your app, you should specify the component name.
2. **Action**
    + A string that specifies the generic action to perform (such as `view` or `pick`
    + You can specify your own actions for use by intents within your app (or for use by other apps to invoke components in your app), but you usually specify actions constants defined by the [Intent](https://developer.android.com/reference/android/content/Intent) class or other framework classes. Here's some common actions for starting an activity:

    | ACTION_VIEW | Use this action in an intent with `startActivity()` when you have some information that an activity acn show to the user such as photo to view in a gall                                                                       |
    |-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | ACTION_SEND | Also known as the `share` intent, you should use this in an intent with `startActivity()` when you have some data that the user can share through another app such as email app or social screen in the system's Settings app. |

3. **Data**
    + The URI (a [Uri](https://developer.android.com/reference/android/net/Uri) that references the data to be acted on and/or the MIME type of that data.
    + For example, if the action is `ACTION_EDIT`, the  data should contain the URI of the document to edit.
    + It's often important to specify the type of data (its MIME type) in addition to its URI. 
    + To set only the data URI, call `setData()`. To set only the MIME type, call the `setType()`. If necessary, you can set both explicitly with `setDataAndType()`.
4. **Category**
    + A string containing additional information about the kind of the component that should handle the intent. 
    + Any number of category can be placed in an intent, but most intents do not require a category. Here are some common 

    | CATEGORY_BROWSABLE | The target activity allows itself to be started by a web browser to display data referenced by a link, such a image or an e-mail message. |
    |--------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
    | CATEGORY_LAUCHER   | The activity is the initial activity of a task and is listed in the system's application launcher                                         |

5. **Extras**
    + Key-value pairs that carry additional information required to accomplish the requested action. Just as some actions use particular kinds of data URIs, some actions also use particular extras.
    + You can add extra data with various `putExtra()` method, and each accepting two parameters: the `key` name and the `value`. 
6. **Flags**
    + Flags are defined in the `Intent` class that function as metadata for the intent.
    + The flags may instruct the Android system how to launch an activity (for example, which task the activity should belong to).

### Example of Explicit Intent
+ An explicit intent is one that you use to launch a specific app component, such as a particular activity or service in your app.
+ To create an explicit intent, define the component name for the `Intent` object.
+ For example, if you built a service in your app, named `DownloadService` designed to download a file from the web, you can start it with the following code.
+ Remember that the `Intent(Context, Class)` constructor supplies the app `Context` and the component a `Class` object. As such, this intent explicitly starts the `DownloadService` in the app
```kotlin
// Executed in an Activity, so 'this' is the Context
// The fileUrl is a string URL, such as "http://www.example.com/image.png"
val downloadIntent = Intent(this, DownloadService::class.java).apply {
    data = Uri.parse(fileUrl)
}
startService(downloadIntent)
```

### Example of Implicit Intent
+ Using an implicit intent can be useful when your app cannot perform the action, but other apps probably can and you'd like the user to pick which app to use.
+ For example, if you have content that you want to share with other people, create an intent with `ACTION_SEND` action and add extras that specify the content to share.
+ When the `startActivity()` is called, the system examines all of the installed apps to determine which ones can handle this kind of intent (an intent with the `ACTION_SEND` action and that carries `text/plain` data).
+ If there's only one app that can handle it, the app opens immediately and given the intent, otherwise it will catch the `ActivityNotFoundException`
+ If multiple activities accept the `intent`, the system displays a dialog such the chooser dialog, so the user can pick which app to use.
```kotlin
// Create the text message with a string.
val sendIntent = Intent().apply {
    action = Intent.ACTION_SEND
    putExtra(Intent.EXTRA_TEXT, textMessage)
    type = "text/plain"
}

// Try to invoke the intent.
try {
    startActivity(sendIntent)
} catch (e: ActivityNotFoundException) {
    // Define what your app should do if no activity can handle the intent.
}
```kotlin
<div style="display: block; margin: auto;" align="center">
    <img src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/e188323e-c15c-417b-870c-434b8804eb91" width="743px" alt="A chooser dialog">
    <p>A chooser dialog</p>
</div>
```

### Forcing an app Chooser
+ To show the chooser, create an `Intent` using `createChooser()` and pass it to `startActivity()`. 
```kotlin
val sendIntent = Intent(Intent.ACTION_SEND)
...kotlin

// Always use string resources for UI text.
// This says something like "Share this photo with"
val title: String = resources.getString(R.string.chooser_title)
// Create intent to show the chooser dialog
val chooser: Intent = Intent.createChooser(sendIntent, title)

// Verify the original intent will resolve to at least one activity
if (sendIntent.resolveActivity(packageManager) != null) {
    startActivity(chooser)
}
```

### Receiving an Implicit Intent
+ To advertise which implicit intents your app can receive, declare one or more intent filters for each of your app components with an `<intent-filter>` element in your [manifest file](https://developer.android.com/guide/topics/manifest/manifest-intro).
+ The system delivers an implicit intent to your app component only if the intent can pass through one of your intent filters.
+ An app component should declare separate filters for each filters for each unique job it can do. For example, one activity in an image `gallery` app may have two filters: one `filter` to `view` an image, and another `filter` to `edit` an image. 
+ Each intent filter is defined by an `<intent-filter>` element in the app's manifest file, nested in the corresponding app component (such as an `<activity>` element).
+ In each app component that includes an `<intent-filter>` element, explicitly set a value. for `android:exported`. This attributes indicates whether the app component is `accessible` to other apps.
+ If an activity, service, or broadcast receiver in your app uses intent filters and doesn't explicitly set the value for `android:exported`, your app can't be installed on a device that runs android 12 or higher.
+ Inside the `<intent-filter>`, you can specify the type of intents to accepts using one or more of these three `elements`:
1. **<action>**
    + Declares the intent action accepted, in the `name` attribute. The value must be the literal string value of an action, not the class constant.
2. **<data>**
    + Declares the type of data accepted, using one or more attributes that specify various aspects of the data URI (`scheme`, `host`, `port`, and `path`) and MIME type.
3. **<category>**
    + Declares the intent category accepted, in the `name` attribute. The value must be the literal string value of an action, not the class constant.

+ To receive implicit intents, you must include the `CATEGORY_DEFAULT` category in the intent filter. The methods `startActivity()` and `startActivityForResult()` treat all intents as if they declared the `CATEGORY_DEFAULT` category.
+ If you don't declare this category in your intent filter, no implicit intents will resolve to your activity.

### Intent Resolution
+ When the system receives an implicit intent to start an activity, it searches for the best activity for the intent by comparing it to intent filters based on three aspects.
1. Action
2. Data (both URI and data type)
3. Category

### Action Test 
+ To specify accepted intent actions, an intent filter can declare zero or more [<action>](https://developer.android.com/guide/topics/manifest/action-element) elements, as shown in the following example:
```xml
<intent-filter>
    <action android:name="android.intent.action.EDIT" />
    <action android:name="android.intent.action.VIEW" />
    ...
</intent-filter>
```

+ To pass this filter, the action specified in the `Intent` must matched one of the actions listed in the filter.

### Category Test
+ For an intent to pass the category test, every category in the `Intent` must match a category in the filter. 
+ The reverse is not necessary - the intent filter may declare more categories than are specified in the `Intent` and the `Intent` still passes.
```xml
<intent-filter>
    <action android:name="android.intent.action.EDIT" />
    <action android:name="android.intent.action.VIEW" />
    ...
</intent-filter>
```

### Data Test 
+ To specify accepted intent data, an intent filter can declare zero or more `<data>` elements, as shown in the following example.
```xml
<intent-filter>
    <data android:mimeType="video/mpeg" android:scheme="http" ... />
    <data android:mimeType="audio/mpeg" android:scheme="http" ... />
    ...
</intent-filter>
```

+ Each `<data>` element can specify a URI structure and a data type (MIME media type). Each part of the URI is seperate attribute: `scheme`, `host`, `port`, and `path`:
$$<scheme>://<host>:<port>/<path>$$

+ In this URI, the scheme is `content`, the host is `com.example.project`, the port is `200` and the path is `folder/subfolder/etc/`.