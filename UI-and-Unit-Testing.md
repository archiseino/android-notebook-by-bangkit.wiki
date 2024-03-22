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

### Unit Test
+ Unit test is a step of testing where we test the component / part individually. Well, the components are we talking about is a `class`, `method`` and a `module`.
+ We can do the procedure of unit test by giving an input and expected the output is what we want or not.

### UI Test
+ UI test in other hand are some mechanism testing to give some simulation how the user interact with the `apps`, so the user behavior is what we expect and predict in the UI test.
+ Normally UI test are done by making some scenario such as filling the form data, swipe the screen or maybe touch the botton.