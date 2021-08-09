## Setting up the Gradle project

Gradle is a build tool used for many JVM languages and frameworks. You can use it to set up and build Java and Kotlin projects, both client-side (for desktop or Android) or server-side applications (for example Spring).

The first step is setting up a plain Gradle project. How exactly this is done depends on the platform or framework you want to base on.

* Android: Install Android Studio and create a new project with your preferred language
* Spring: Use the [Spring Initializr](https://start.spring.io/) to create a new project with your preferred language, don't forget to select Gradle. Open the project in the IDE of your choice

When that is done, you will find one or more `build.gradle` files that define parameters of your project, most important the libraries your project depends on. Search for a `dependencies` block (for Android, it is in `app/build.gradle`, for Spring in the root-level file). You need to to add appkit here. Don't get confused with the `dependencies` block inside `buildscripts`, that's not for the project dependencies, but for dependencies Gradle needs to build the project.

For **desktop and server-side applications**, it is just one line to add. At the day of writing, you should use the latest Snapshot build `develop-a47bd4e8-SNAPSHOT` to get the latest improvements:

    implementation ('org.ergoplatform:ergo-appkit_2.11:develop-a47bd4e8-SNAPSHOT')

When you resync your project now, Gradle fetches Appkit and all needed libraries and add them to your classpath.

Things are a bit more complicated when targeting **Android**. Some older Android versions run an older version of Java, and while Appkit itself is compatible, some of the libraries it uses is not. So you need some more steps to do:

Make sure core libary desugaring is enabled by checking if the app's `build.gradle` file contains the needed dependency and option [as described here](https://developer.android.com/studio/write/java8-support#library-desugaring)

Additionally, you have to tell gradle to exclude the libraries that are not compatible with Android, but to use compatible versions instead. That is done by changing the line above like this:

    implementation ('org.ergoplatform:ergo-appkit_2.11:develop-a47bd4e8-SNAPSHOT') {
        exclude group: 'org.bouncycastle', module: 'bcprov-jdk15on'
        exclude group: 'org.bitbucket.inkytonik.kiama', module: 'kiama_2.11'
    }
    // kiama needs an own build for JRE7 compatibility
    implementation "com.github.MrStahlfelge.kiama:core_2.11:2.1.1"
    implementation "com.github.MrStahlfelge.kiama:library_2.11:2.1.1"
    implementation "org.bouncycastle:bcprov-jdk15to18:1.66"

And there you go!

## What to start with
Now you have Appkit enabled in your project, but what can you do know? Appkit provides methods for the following tasks:

* Fetch data from Ergo Explorer API
* Interface with Ergo Node, both public and private methods
* Helper methods to handle cryptographics like calculating PK addresses from secrets