The build is non-trivial as there are recursive subprojects which this app depends on. Also, when things aren't working correctly the gradle outputs don't seem to highlight what's missing. Here are some hard-learnt notes based on my experience understanding and troubleshooting the project builds.

The project should be able to be built in Android Studio, from the command-line using Gradle tasks, and using the custom scripts.

To build correctly in Android Studio and/or the command-line using Gradle tasks:

* Do _not_ use the default git clone command (as suggested by github.com in the web UI) which can lead to trouble that are hard to pin-down. Instead follow the git clone instructions in the README.md file. The submodules - and their submodules - need to be correctly initialised.
* Gradle needs ANDROID_HOME to be set, and it must point to the root of your Android SDK. You probably also need your path to include various Android SDK paths, including the `platform-tools` folder.
* For Gradle, `cd` into the folder you cloned the project into. Then run `./gradlew tasks` to obtain a list of the many and various build tasks.

The following set of tasks indicates **Gradle cannot find your Android SDK** i.e. `ANDROID_HOME` is not set correctly.
```
./gradlew tasks
Downloading https://services.gradle.org/distributions/gradle-5.6.4-all.zip
.....................................................................................................................................

Welcome to Gradle 5.6.4!

Here are the highlights of this release:
 - Incremental Groovy compilation
 - Groovy compile avoidance
 - Test fixtures for Java projects
 - Manage plugin versions via settings script

For more details see https://docs.gradle.org/5.6.4/release-notes.html

Starting a Gradle Daemon (subsequent builds will be faster)

> Task :tasks

------------------------------------------------------------
Tasks runnable from root project
------------------------------------------------------------

Android tasks
-------------
sourceSets - Prints out all the source sets defined in this project.

Build tasks
-----------
assemble - Assembles all variants of all applications and secondary packages.
assembleAndroidTest - Assembles all the Test applications.
build - Assembles and tests this project.
buildDependents - Assembles and tests this project and all projects that depend on it.
buildNeeded - Assembles and tests this project and all projects it depends on.
clean - Deletes the build directory.
cleanBuildCache - Deletes the build cache directory.

Build Setup tasks
-----------------
init - Initializes a new Gradle build.
wrapper - Generates Gradle wrapper files.

Help tasks
----------
buildEnvironment - Displays all buildscript dependencies declared in root project 'android'.
components - Displays the components produced by root project 'android'. [incubating]
dependencies - Displays all dependencies declared in root project 'android'.
dependencyInsight - Displays the insight into a specific dependency in root project 'android'.
dependentComponents - Displays the dependent components of components in root project 'android'. [incubating]
help - Displays a help message.
kotlinDslAccessorsReport - Prints the Kotlin code for accessing the currently available project extensions and conventions.
model - Displays the configuration model of root project 'android'. [incubating]
projects - Displays the sub-projects of root project 'android'.
properties - Displays the properties of root project 'android'.
tasks - Displays the tasks runnable from root project 'android' (some of the displayed tasks may belong to subprojects).

Install tasks
-------------
uninstallAll - Uninstall all applications.

Verification tasks
------------------
check - Runs all checks.
connectedCheck - Runs all device checks on currently connected devices.
deviceCheck - Runs all device checks using Device Providers and Test Servers.

To see all tasks and more detail, run gradlew tasks --all

To see more detail about a task, run gradlew help --task <task>

BUILD SUCCESSFUL in 1m 13s
1 actionable task: 1 executed
```

Once `ANDROID_HOME` is set correctly the list enlarges significantly - here's the current list:
```
./gradlew tasks
Starting a Gradle Daemon, 1 incompatible Daemon could not be reused, use --status for details

> Configure project :ics-openvpn-main
WARNING: API 'variant.getMergeAssets()' is obsolete and has been replaced with 'variant.getMergeAssetsProvider()'.
It will be removed at the end of 2019.
For more information, see https://d.android.com/r/tools/task-configuration-avoidance.
To determine what is calling variant.getMergeAssets(), use -Pandroid.debug.obsoleteApi=true on the command line to display more information.
WARNING: API 'variant.getExternalNativeBuildTasks()' is obsolete and has been replaced with 'variant.getExternalNativeBuildProviders()'.
It will be removed at the end of 2019.
For more information, see https://d.android.com/r/tools/task-configuration-avoidance.
To determine what is calling variant.getExternalNativeBuildTasks(), use -Pandroid.debug.obsoleteApi=true on the command line to display more information.

> Task :tasks

------------------------------------------------------------
Tasks runnable from root project
------------------------------------------------------------

Android tasks
-------------
androidDependencies - Displays the Android dependencies of the project.
signingReport - Displays the signing info for the base and test modules
sourceSets - Prints out all the source sets defined in this project.

Build tasks
-----------
assemble - Assemble main outputs for all the variants.
assembleAndroidTest - Assembles all the Test applications.
assembleBasic - Assembles main outputs for all Basic variants.
assembleDebug - Assembles main outputs for all Debug variants.
assembleDev - Assembles main outputs for all Dev variants.
assembleHome - Assembles main outputs for all Home variants.
assembleRelease - Assembles main outputs for all Release variants.
assembleSkeleton - Assembles main outputs for all Skeleton variants.
assembleUi - Assembles main outputs for all Ui variants.
build - Assembles and tests this project.
buildDependents - Assembles and tests this project and all projects that depend on it.
buildNeeded - Assembles and tests this project and all projects it depends on.
bundle - Assemble bundles for all the variants.
bundleBasic - Assembles bundles for all Basic variants.
bundleDebug - Assembles bundles for all Debug variants.
bundleDev - Assembles bundles for all Dev variants.
bundleHome - Assembles bundles for all Home variants.
bundleRelease - Assembles bundles for all Release variants.
clean - Deletes the build directory.
cleanBuildCache - Deletes the build cache directory.
compileBasicDebugAndroidTestSources
compileBasicDebugSources
compileBasicDebugUnitTestSources
compileBasicReleaseSources
compileBasicReleaseUnitTestSources
compileDevDebugAndroidTestSources
compileDevDebugSources
compileDevDebugUnitTestSources
compileDevReleaseSources
compileDevReleaseUnitTestSources
compileHomeDebugAndroidTestSources
compileHomeDebugSources
compileHomeDebugUnitTestSources
compileHomeReleaseSources
compileHomeReleaseUnitTestSources
compileSkeletonDebugAndroidTestSources
compileSkeletonDebugSources
compileSkeletonDebugUnitTestSources
compileSkeletonReleaseSources
compileSkeletonReleaseUnitTestSources
compileUiDebugAndroidTestSources
compileUiDebugSources
compileUiDebugUnitTestSources
compileUiReleaseSources
compileUiReleaseUnitTestSources
extractSkeletonDebugAnnotations - Extracts Android annotations for the skeletonDebug variant into the archive file
extractSkeletonReleaseAnnotations - Extracts Android annotations for the skeletonRelease variant into the archive file
extractUiDebugAnnotations - Extracts Android annotations for the uiDebug variant into the archive file
extractUiReleaseAnnotations - Extracts Android annotations for the uiRelease variant into the archive file

Build Setup tasks
-----------------
init - Initializes a new Gradle build.
wrapper - Generates Gradle wrapper files.

Cleanup tasks
-------------
lintFix - Runs lint on all variants and applies any safe suggestions to the source code.

Help tasks
----------
buildEnvironment - Displays all buildscript dependencies declared in root project 'android'.
components - Displays the components produced by root project 'android'. [incubating]
dependencies - Displays all dependencies declared in root project 'android'.
dependencyInsight - Displays the insight into a specific dependency in root project 'android'.
dependentComponents - Displays the dependent components of components in root project 'android'. [incubating]
help - Displays a help message.
kotlinDslAccessorsReport - Prints the Kotlin code for accessing the currently available project extensions and conventions.
model - Displays the configuration model of root project 'android'. [incubating]
projects - Displays the sub-projects of root project 'android'.
properties - Displays the properties of root project 'android'.
tasks - Displays the tasks runnable from root project 'android' (some of the displayed tasks may belong to subprojects).

Install tasks
-------------
installBasicDebug - Installs the DebugBasic build.
installBasicDebugAndroidTest - Installs the android (on device) tests for the BasicDebug build.
installDevDebug - Installs the DebugDev build.
installDevDebugAndroidTest - Installs the android (on device) tests for the DevDebug build.
installHomeDebug - Installs the DebugHome build.
installHomeDebugAndroidTest - Installs the android (on device) tests for the HomeDebug build.
installSkeletonDebugAndroidTest - Installs the android (on device) tests for the SkeletonDebug build.
installUiDebugAndroidTest - Installs the android (on device) tests for the UiDebug build.
uninstallAll - Uninstall all applications.
uninstallBasicDebug - Uninstalls the DebugBasic build.
uninstallBasicDebugAndroidTest - Uninstalls the android (on device) tests for the BasicDebug build.
uninstallBasicRelease - Uninstalls the ReleaseBasic build.
uninstallDevDebug - Uninstalls the DebugDev build.
uninstallDevDebugAndroidTest - Uninstalls the android (on device) tests for the DevDebug build.
uninstallDevRelease - Uninstalls the ReleaseDev build.
uninstallHomeDebug - Uninstalls the DebugHome build.
uninstallHomeDebugAndroidTest - Uninstalls the android (on device) tests for the HomeDebug build.
uninstallHomeRelease - Uninstalls the ReleaseHome build.
uninstallSkeletonDebugAndroidTest - Uninstalls the android (on device) tests for the SkeletonDebug build.
uninstallUiDebugAndroidTest - Uninstalls the android (on device) tests for the UiDebug build.

Verification tasks
------------------
check - Runs all checks.
connectedAndroidTest - Installs and runs instrumentation tests for all flavors on connected devices.
connectedBasicDebugAndroidTest - Installs and runs the tests for basicDebug on connected devices.
connectedCheck - Runs all device checks on currently connected devices.
connectedDevDebugAndroidTest - Installs and runs the tests for devDebug on connected devices.
connectedHomeDebugAndroidTest - Installs and runs the tests for homeDebug on connected devices.
connectedSkeletonDebugAndroidTest - Installs and runs the tests for skeletonDebug on connected devices.
connectedUiDebugAndroidTest - Installs and runs the tests for uiDebug on connected devices.
deviceAndroidTest - Installs and runs instrumentation tests using all Device Providers.
deviceCheck - Runs all device checks using Device Providers and Test Servers.
lint - Runs lint on all variants.
lintBasicDebug - Runs lint on the BasicDebug build.
lintBasicRelease - Runs lint on the BasicRelease build.
lintDevDebug - Runs lint on the DevDebug build.
lintDevRelease - Runs lint on the DevRelease build.
lintHomeDebug - Runs lint on the HomeDebug build.
lintHomeRelease - Runs lint on the HomeRelease build.
lintSkeletonDebug - Runs lint on the SkeletonDebug build.
lintSkeletonRelease - Runs lint on the SkeletonRelease build.
lintUiDebug - Runs lint on the UiDebug build.
lintUiRelease - Runs lint on the UiRelease build.
lintVitalBasicRelease - Runs lint on just the fatal issues in the basicRelease build.
lintVitalDevRelease - Runs lint on just the fatal issues in the devRelease build.
lintVitalHomeRelease - Runs lint on just the fatal issues in the homeRelease build.
test - Run unit tests for all variants.
testBasicDebugUnitTest - Run unit tests for the basicDebug build.
testBasicReleaseUnitTest - Run unit tests for the basicRelease build.
testDevDebugUnitTest - Run unit tests for the devDebug build.
testDevReleaseUnitTest - Run unit tests for the devRelease build.
testHomeDebugUnitTest - Run unit tests for the homeDebug build.
testHomeReleaseUnitTest - Run unit tests for the homeRelease build.
testSkeletonDebugUnitTest - Run unit tests for the skeletonDebug build.
testSkeletonReleaseUnitTest - Run unit tests for the skeletonRelease build.
testUiDebugUnitTest - Run unit tests for the uiDebug build.
testUiReleaseUnitTest - Run unit tests for the uiRelease build.

To see all tasks and more detail, run gradlew tasks --all

To see more detail about a task, run gradlew help --task <task>

BUILD SUCCESSFUL in 10s
1 actionable task: 1 executed
```