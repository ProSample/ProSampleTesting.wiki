<p><a href="https://developer.android.com/training/testing/index.html">https://developer.android.com/training/testing/index.html<br /></a></p>
<h1><span style="font-size: 17px; font-weight: bold; line-height: 1.25em;">Test Types:</span></h1>
<ul>
<li><strong style="line-height: 1.5em;">Local unit tests</strong></li>
</ul>
<p style="margin-left: 80px;"><span style="font-family: Roboto, sans-serif; font-size: 100%;"><span style="font-family: Roboto, sans-serif; font-size: 100%;">These tests run on the local JVM and do not have access to functional Android framework APIs.</span><br /></span></p>
<p style="margin-left: 80px;"><span style="font-family: Roboto, sans-serif; font-size: 100%;">Located at&nbsp;<span style="color: #008000;"><code><var>module-name</var>/src/test/java/</code>.</span></span></p>
<p><strong style="line-height: 1.5em;">&nbsp;</strong></p>
<ul>
<li><strong style="line-height: 1.5em;">Instrumented tests</strong></li>
</ul>
<p style="margin-left: 80px;"><span style="font-family: Roboto, sans-serif; font-size: 100%;">These are all tests that must run on an Android hardware device or an Android emulator.</span></p>
<p style="margin-left: 80px;"><span style="font-family: Roboto, sans-serif; font-size: 100%;"><span style="font-family: Roboto, sans-serif; font-size: 100%;">Located at&nbsp;</span><span style="color: #008000;"><code><var>module-name</var>/src/androidTest/java/</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">.</span></span></span></p>
<p>&nbsp;</p>
<p><span style="font-family: Roboto, sans-serif; font-size: 100%;"><span style="color: #008000;"><span style="font-family: Roboto, sans-serif; font-size: 100%;"><span style="background-color: #99ccff;"><em><span style="background-color: #d0eaf5;"><span style="font-family: Roboto, sans-serif; font-size: 100%;">However, the&nbsp;</span>local unit tests<span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;and&nbsp;</span>instrumented tests</span><span style="font-family: Roboto, sans-serif; font-size: 100%;"><span style="background-color: #d0eaf5;">&nbsp;described above are just terms that help distinguish the tests that run on your local JVM from the tests that run on the Android platform (on a hardware device or emulator). The real testing types that you should understand when building a complete test suite are described in the following table.</span></span></em></span></span></span></span></p>
<p>&nbsp;</p>
<table style="border: 0px; width: 939px; background-color: #f7f7f7;" border="0">
<tbody>
<tr>
<th>Type</th><th>Subtype</th><th>Description</th>
</tr>
<tr>
<td style="border-color: #dddddd;" rowspan="3">Unit tests</td>
</tr>
<tr>
<td style="border-color: #dddddd;">Local Unit Tests</td>
<td style="border-color: #dddddd;">Unit tests that run locally on the Java Virtual Machine (JVM). Use these t<a href="/w/page/111107257/TDD">TDD</a> <a href="/w/page/111107257/TDD">TDD</a> <a href="/w/page/111107257/TDD">TDD</a> ests to minimize execution time when your tests have no Android framework dependencies or when you can mock the Android framework dependencies.</td>
</tr>
<tr>
<td style="border-color: #dddddd;">Instrumented unit tests</td>
<td style="border-color: #dddddd;">Unit tests that run on an Android device or emulator. These tests have access to&nbsp;<code><a href="https://developer.android.com/reference/android/app/Instrumentation.html">Instrumentation</a></code>information, such as the&nbsp;<code><a href="https://developer.android.com/reference/android/content/Context.html">Context</a></code>&nbsp;of the app you are testing. Use these tests when your tests have Android dependencies that mock objects cannot satisfy.</td>
</tr>
<tr>
<td style="border-color: #dddddd;" rowspan="3">Integration Tests</td>
</tr>
<tr>
<td style="border-color: #dddddd;">Components within your app only</td>
<td style="border-color: #dddddd;">This type of test verifies that the target app behaves as expected when a user performs a specific action or enters a specific input in its activities. For example, it allows you to check that the target app returns the correct UI output in response to user interactions in the app&rsquo;s activities. UI testing frameworks like&nbsp;<a href="https://developer.android.com/tools/testing-support-library/index.html#Espresso">Espresso</a>allow you to programmatically simulate user actions and test complex intra-app user interactions.</td>
</tr>
<tr>
<td style="border-color: #dddddd;">Cross-app Components</td>
<td style="border-color: #dddddd;">This type of test verifies the correct behavior of interactions between different user apps or between user apps and system apps. For example, you might want to test that your app behaves correctly when the user performs an action in the Android Settings menu. UI testing frameworks that support cross-app interactions, such as&nbsp;<a href="https://developer.android.com/topic/libraries/testing-support-library/index.html#UIAutomator">UI Automator</a>, allow you to create tests for such scenarios.<br /><br /></td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>Building Local Unit Tests</h2>
<p>In your app's top-level&nbsp;<code>build.gradle</code>&nbsp;file, you need to specify these libraries as dependencies:</p>
<table style="width: 50%;" border="0">
<tbody>
<tr>
<td style="width: 50%;">
<pre>dependencies {
 // Required -- JUnit 4 framework
 testCompile 'junit:junit:4.12'
 // Optional -- Mockito framework
 testCompile 'org.mockito:mockito-core:1.10.19'
}</pre>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>&nbsp;</p>
<ul>
<li><span style="font-family: Roboto, sans-serif; font-size: 100%;">Your local unit test class should be written as a JUnit 4 test class.&nbsp;</span><a style="line-height: 1.5em;" href="http://junit.org/">JUnit</a><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;is the most popular and widely-used unit testing framework for Java.</span></li>
<li><span style="font-family: Roboto, sans-serif; font-size: 100%;">To create a basic JUnit 4 test class, create a Java class that contains one or more test methods. A test method begins with the&nbsp;</span><code style="line-height: 1.5em;">@Test</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;annotation and contains the code to exercise and verify a single functionality in the component that you want to test.</span></li>
<li><span style="font-family: Roboto, sans-serif; font-size: 100%;">To test that components in your app return the expected results, use the&nbsp;</span><a style="font-family: Roboto, sans-serif; font-size: 100%; line-height: 1.2em;" href="http://junit.org/javadoc/latest/org/junit/Assert.html">junit.Assert</a><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;methods to perform validation checks (or&nbsp;</span><em style="font-family: Roboto, sans-serif; font-size: 100%; line-height: 1.2em;">assertions</em><span style="font-family: Roboto, sans-serif; font-size: 100%;">) to compare the state of the component under test against some expected value. To make tests more readable, you can use&nbsp;</span><a style="font-family: Roboto, sans-serif; font-size: 100%; line-height: 1.2em;" href="https://github.com/hamcrest">Hamcrest matchers</a><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;(such as the&nbsp;</span><code style="font-size: 100%; line-height: 1.2em;">is()</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;and&nbsp;</span><code style="font-size: 100%; line-height: 1.2em;">equalTo()</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;methods) to match the returned result against the expected result.</span></li>
</ul>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>Building Instrumented Unit Tests</h2>
<p>Before you begin, you should&nbsp;<a href="https://developer.android.com/tools/testing-support-library/index.html#setup">download the Android Testing Support Library Setup</a>, which provides APIs that allow you to quickly build and run instrumented test code for your apps. The Testing Support Library includes a JUnit 4 test runner (<a href="https://developer.android.com/tools/testing-support-library/index.html#AndroidJUnitRunner">AndroidJUnitRunner</a>&nbsp;) and APIs for functional UI tests (<a href="https://developer.android.com/tools/testing-support-library/index.html#Espresso">Espresso</a>and&nbsp;<a href="https://developer.android.com/tools/testing-support-library/index.html#UIAutomator">UI Automator</a>).</p>
<p>You also need to configure the Android testing dependencies for your project to use the test runner and the rules APIs provided by the Testing Support Library. To simplify your test development, you should also include the&nbsp;<a href="https://github.com/hamcrest">Hamcrest</a>&nbsp;library, which lets you create more flexible assertions using the Hamcrest matcher APIs.</p>
<p><strong>Caution:</strong><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;If your build configuration includes a&nbsp;</span><code>compile</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;dependency for the&nbsp;</span><code>support-annotations</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;library&nbsp;</span><strong>and</strong><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;an&nbsp;</span><code>androidTestCompile</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">dependency for the&nbsp;</span><code>espresso-core</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;library, your build might fail due to a dependency conflict. To resolve, update your dependency for&nbsp;</span><code>espresso-core</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;as follows:</span></p>
<p>In your app's top-level&nbsp;<code>build.gradle</code>&nbsp;file, you need to specify these libraries as dependencies:</p>
<table style="width: 50%;" border="0">
<tbody>
<tr>
<td>
<pre>dependencies {
 androidTestCompile 'com.android.support:support-annotations:24.0.0'
 androidTestCompile 'com.android.support.test:runner:0.5'
 androidTestCompile 'com.android.support.test:rules:0.5'
 // Optional -- Hamcrest library
 androidTestCompile 'org.hamcrest:hamcrest-library:1.3'
 // Optional -- UI testing with Espresso
 androidTestCompile 'com.android.support.test.espresso:espresso-core:2.2.2'
 // Optional -- UI testing with UI Automator
 androidTestCompile 'com.android.support.test.uiautomator:uiautomator-v18:2.1.2'
}</pre>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><em><strong>Caution:</strong><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;If your build configuration includes a&nbsp;</span><code>compile</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;dependency for the&nbsp;</span><code>support-annotations</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;library&nbsp;</span><strong>and</strong><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;an&nbsp;</span><code>androidTestCompile</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">dependency for the&nbsp;</span><code>espresso-core</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;library, your build might fail due to a dependency conflict. To resolve, update your dependency for&nbsp;</span><code>espresso-core</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;as follows:</span></em></p>
<table style="width: 50%;" border="0">
<tbody>
<tr>
<td>
<pre>androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2',{
 exclude group:'com.android.support',module:'support-annotations'
})</pre>
</td>
</tr>
</tbody>
</table>
<p><span style="font-family: Roboto, sans-serif; font-size: 100%;">To use JUnit 4 test classes, make sure to specify&nbsp;</span><a href="https://developer.android.com/reference/android/support/test/runner/AndroidJUnitRunner.html"><code>AndroidJUnitRunner</code></a><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;as the default test instrumentation runner in your project by including the following setting in your app's module-level&nbsp;</span><code>build.gradle</code><span style="font-family: Roboto, sans-serif; font-size: 100%;">&nbsp;file:</span></p>
<table style="width: 50%;" border="0">
<tbody>
<tr>
<td>
<pre>android {
 defaultConfig {
 testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
 }}</pre>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>&nbsp;</p>