
## App Fundamentals
+ This section is the Notes of the App Basic that consist of Resources and Manifest File, and this is the general overview of that.

+ Basically the `App Components` for an Android app is consist of 4 types such as:

### [Activities](https://developer.android.com/guide/components/activities/intro-activities)
---
+ One can imagine it represent the entry point for interacting with the user.	
+ One example is you can open an Camera App when using the Email App for composing a new email for share a picture.

### [Service](https://developer.android.com/guide/components/services)
---
+ Service is a general purpose entry point for keeping an app running in the background.
+ It is a component that runs in the background to perform long-running operations or to perform work for remote processes. A service does not provide a user interface.
+ One can imagine that a service might play music in the background while the user is in a different app (or maybe fetch a data over network).
+ There are two types of services to tell the system how to manage an app: `Started Services` and `Bound Services`
	1. **Started services**  tell the system to keep them running until their work is completed. This might be to sync some data in the background or play music even after the user leaves the app. Syncing data in the background or playing music represent different types of started services.
	2. **Bound services**  run because some other app (or the system) has said that it wants to make use of the service. A bound service provides an API to another process, and the system knows there is a dependency between these processes. So if process A is bound to a service in process B, the system knows that it needs to keep process B and its service running for A. Further, if process A is something the user cares about, then it knows to treat process B as something the user also cares about.

### [Broadcast Receiver](https://developer.android.com/reference/android/content/BroadcastReceiver)
---
+ A `broadcast receiver` is a component that let's the system deliver events to the app outside of a regular user flow, so the app can respond to the system-wide `broadcast announcements`.
+ So, for example, an app can schedule an alarm to post a notification to tell the user about an upcoming event. Because the alarm is delivered to a  `BroadcastReceiver`  in the app, there is no need for the app to remain running until the alarm goes off.  

### [Content Providers](https://developer.android.com/guide/topics/providers/content-providers)
+ A content provider manages a shared set of data app you can store in the `file system`.
+ Through the `content provider`, other apps can query or modify the data, if the content provider permits it.

