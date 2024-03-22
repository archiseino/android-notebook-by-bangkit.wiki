
## Android UI and Unit Test
[Fundamental of Testing](#fundamental-of-testing) | [Defining a Testing Strategy](#defining-a-testing-strategy) | [Unit Test](#unit-test) | [UI Test](#ui-test)

### Fundamentals of Testing
***
#### Subject
+ There are different types of test depending on the subject
	1. Functional testing: does my app do what it's supposed to?
	2. Performance testing: does it do it quickly and efficiently?
	3. Accessibility testing: does it work well with accessibility services?
	4. Compatibility testing: does it work well on every device and API level?

#### Scope
+ Tests also vary depending on size, or degree or isolation
	1. `Unit tests` or `small tests` only verify a very small portion of the app, such as a method or class.
	2. `End-to-end` tests or `big tests` verify larger parts of the app at the same time, such as a whole screen or user flow.
	3. `Medium tests` are in between and check the integration between two or more units.

<div style="display: block; margin: auto;" align="center">
    <img height="450" src="https://github.com/archiseino/android-notebook-by-bangkit/assets/162825947/5f1e3992-3b38-4bb2-8c81-a08298eaabc5">
    <p>Test scope in typical android application</p>
</div>

### Instrumented vs Local Test
+ You also can run the test on an Android device or on another computer:
	1. `Instrumented test` run on an Android device, either physical or emulated. The app is built and installed alongside a test app injects command and read the state. Normally this test are UI test.
	2. `Local tests` execute on your development machine or a server, so they're also called host-side tests. They're usually small and fast, isolating the subject under test from the rest of the app.

### Defining a testing strategy
+ A good testing strategy finds an appropriate balance between the `fidelity` of a test, its `speed` and its `reliability`.
+ `Higher fidelity` tests are run on emulated devices or physical devices itself, otherwise the `Lower fidelity` tests might run on your local workstation JVM.
+ Just to be note, the `Higher fidelity tests are often smaller and required more resources, so not every test should be a high-fidelity test.
	1. Flaky tests. Errors occur even in correctly designed and implemented test runs. For example, when running a test on a real device, an automatic update might start in the middle of a test and cause it to fail. Subtle race conditions in your code might occur only a small percentage of the time. Tests that do not pass 100% of the time are flaky.
	2. Testable architecture. With a testable app architecture, the code follows a structure that allows you to easily test different parts of it in isolation.
	3. Approaches to Decoupling
+ If you can extract a part of a function, class or a module from the rest. It can be easier and more effective to testing it. This is known as `decoupling`.

+ Common Decoupling techniques include the following.
	1. Split an app into layers such as Presentation, Domain, and Data. You can also split an app into modules, one per feature.
	2. Avoid adding logic to entities that have large dependencies, such as activities and fragments. Use these classes as entry points to the framework and move UI and business logic elsewhere, such as to a `Composable`, `ViewModel`, or domain layer.
	3. Avoid direct framework dependencies in classes containing business logic. For example, [don't use Android Contexts in ViewModels](https://medium.com/androiddevelopers/locale-changes-and-the-androidviewmodel-antipattern-84eb677660d9).
	4. Make dependencies easy to replace. For example, use [interfaces](https://en.wikipedia.org/wiki/Interface_segregation_principle) instead of concrete implementations. Use [Dependency injection](https://developer.android.com/training/dependency-injection) even if you don't use a DI framework.

#### Essential unit tests
+ When following best practice, you should ensure you use the unit tests in following scenarios
	1. Unit tests for ViewModels, or presenters.
	2. Unit tests for the data layer, especially repositories. Most of the data layer should be platform-independent. Doing so enables test doubles to replace database modules and remote data sources in tests. See the guide on [using test doubles in Android](https://developer.android.com/training/testing/fundamentals/test-doubles)
	3. Unit tests for other platform-independent layers such as the Domain layer, as with use cases and interactors.
	4. Unit tests for utility classes such as string manipulation and math.

#### Using test double in Android
+ When designing the testing strategy for an element or system, there are three related testing aspects
	1. Scope: How much of the code does the test touch? Tests can verify a single method, the entire application, or somewhere in between. The tested scope is under test and commonly refer to it as the Subject Under Test, though also the System Under Test or the Unit Under Test.
	2. Speed: How fast does the test run? Test speeds can vary from milli-seconds to several minutes.
	3. Fidelity: How "real-world" is the test? For example, if part of the code you're testing needs to make a network request, does the test code actually make this network request, or does it fake the result? If the test actually talks with the network, this means it has higher fidelity. The trade-off is that the test could take longer to run, could result in errors if the network is down, or could be costly to use.

#### Isolation and dependencies
+ When you test an element or system you do it in _isolation_. For example, to test a ViewModel you don't need to start an emulator and launch a UI because it doesn't (or shouldn't) depend on the Android framework.
+ When you need to provide a dependency to a subject under a test, it's a common practice to create a _test double_ (or test object). Test doubles are objects that look and act as components in your app but they're created in your test to provide a specific behavior or data.

	| Fake   | A test double that has a "working" implementation of the class, but it is implemented in a way that makes it good for tests but unsuitable for production.<br>Example: an in-memory database.<br>Fakes don't require a mocking framework and are lightweight. They are preferred.                                                                   |
	|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
	| Mock   | A test double that behaves how you program it to behave and that has expectations about its interactions. Mocks will fail tests if their interactions don't match the requirements that you define. Mocks are usually created with a mocking framework to achieve all this.<br>Example: Verify that a method in a database was called exactly once. |
	| Stub   | A test double that behaves how you program it to behave but doesn't have expectations about its interactions. Usually created with a mocking framework. Fakes are preferred over stubs for simplicity.                                                                                                                                              |
	| Dummy  | A test double that is passed around but not used, such as if you just need to provide it as a parameter.<br>Example: an empty function passed as a click callback.                                                                                                                                                                                  |
	| Spy    | A wrapper over a real object which also keeps track of some additional information, similar to mocks. They are usually avoided for adding complexity. Fakes or mocks are therefore preferred over spies.                                                                                                                                            |
	| Shadow | Fake used in Robolectric.                                                                                                                                                                                                                                                                                                                           |

### Replacing Components and dependency injection
+ Replacing components for test doubles becomes more involved and requires the architecture of your app to follow a `testable design`.
+ Instrument UI test that navigates through a full user flow in your app. In that case, you might want to make your test `hermetic`, which means that a test avoid all external dependencies, such as fetching data from the internet. Hence this improves the reliability and performance.
+ You can design your app to achieve this flexibility manually, but we recommend using a [dependency injection](https://developer.android.com/training/dependency-injection) framework like [Hilt](https://developer.android.com/training/dependency-injection/hilt-android) to replace components in your app at test time. See the [Hilt testing guide.](https://developer.android.com/training/dependency-injection/hilt-testing)

### Strategies for Writing a readable tests.
+ One way to thing about the structure of a test is to follow the `Given`, `When` and `Then` Testing mnemonic or `Arrange, Act, Assert` (AAA) testing mnemonic.
	1. `Given`: Setup the objects and the state of the app that you need for your test. For this test, what is "given" is that you have a list of tasks where the task is active.
	2. `When`: Do the actual action on the object you're testing. For this test, it means calling `getActiveAndCompletedStats`.
	3. `Then`: This is where you actually check what happens when you do the action where you check if the test passed or failed. This is usually a number of assert function calls. For this test, it is the two asserts that check you have the correct active and completed percentages.

### Building the Local unit tests
+ A unit test verifies the behavior of a small section of code, the unit under test. It does so by executing that code and checking the result.
+ Unit tests are usually simple but their setup can be problematic when the  _unit under test_  is not designed with testability in mind:
	1. The code that you want to verify needs to be  _accessible_  from a test. For example, you can't test a private method directly. Instead, you test the class using its public APIs.
	2. In order to run unit tests in  _isolation_, the dependencies of the unit under tests must be replaced by components that you control, such as fakes or other  [test doubles](https://developer.android.com/training/testing/fundamentals/test-doubles). This is especially problematic if your code depends on the Android framework.

#### Adding the testing dependencies
+ So basically, you need to add these dependencies in order for using the `JUnit` testing framework
	```kotlin
	dependencies {  // Required -- JUnit 4 framework 
	testImplementation "junit:junit:$jUnitVersion"  
	// Optional -- Robolectric environment  
	testImplementation "androidx.test:core:$androidXTestVersion
	// Optional -- Mockito framework  
	testImplementation "org.mockito:mockito-core:$mockitoVersion" 
	// Optional -- mockito-kotlin  
	testImplementation "org.mockito.kotlin:mockito-kotlin:$mockitoKotlinVersion"  
	// Optional -- Mockk framework  
	testImplementation "io.mockk:mockk:$mockkVersion"
	}
	```

#### Building an Instrumented Testing
+ One thing that Instrumented tests run on Android devices, whether physical or emulated.
+ One thing that you should do is for adding these dependencies
```kotlin
dependencies {
    androidTestImplementation "androidx.test:runner:$androidXTestVersion"
    androidTestImplementation "androidx.test:rules:$androidXTestVersion"
    // Optional -- UI testing with Espresso
    androidTestImplementation "androidx.test.espresso:espresso-core:$espressoVersion"
    // Optional -- UI testing with UI Automator
    androidTestImplementation "androidx.test.uiautomator:uiautomator:$uiAutomatorVersion"
    // Optional -- UI testing with Compose
    androidTestImplementation "androidx.compose.ui:ui-test-junit4:$compose_version"
}
```

#### Espresso 101
+ The core API is small, predictable, and easy to learn and yet remains open for customization. Espresso tests state expectations, interactions, and assertions clearly without the distraction of boilerplate content, custom infrastructure, or messy implementation details getting in the way.
+ Each time your test invokes  [`onView()`](https://developer.android.com/reference/androidx/test/espresso/Espresso#onView(org.hamcrest.Matcher%3Candroid.view.View%3E)), Espresso waits to perform the corresponding UI action or assertion until the following synchronization conditions are met:
	1. The message queue doesn't have any messages that Espresso needs to immediately process.
	2. There are no instances of  `[AsyncTask](https://developer.android.com/reference/android/os/AsyncTask)`  currently executing a task.
	3.  All developer-defined  [idling resources](https://developer.android.com/training/testing/espresso/idling-resource)  are idle.

#### Packages
-   `espresso-core`  - Contains core and basic  `View`  matchers, actions, and assertions. See  [Basics](https://developer.android.com/training/testing/espresso/basics)  and  [Recipes](https://developer.android.com/training/testing/espresso/recipes).
-   [`espresso-web`](https://developer.android.com/training/testing/espresso/web)  - Contains resources for  `WebView`  support.
-   [`espresso-idling-resource`](https://developer.android.com/training/testing/espresso/idling-resource)  - Espresso's mechanism for synchronization with background jobs.
-   `espresso-contrib`  - External contributions that contain  `DatePicker`,  `RecyclerView`  and  `Drawer`  actions, accessibility checks, and  `CountingIdlingResource`.
-   [`espresso-intents`](https://developer.android.com/training/testing/espresso/intents)  - Extension to validate and stub intents for hermetic testing.
-   `espresso-remote`  - Location of Espresso's  [multi-process](https://developer.android.com/training/testing/espresso/multiprocess)  functionality.


