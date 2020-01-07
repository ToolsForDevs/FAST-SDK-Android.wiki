If you're using code interacting with the FAST SDK, like actions from the Actions plugin or logs from the Logger plugin, your code won't compile if you don't include the FAST SDK dependencies in your release builds.

Since you probably don't want to let your users interact with the FAST SDK (**and because you're not allowed to publish the FAST SDK along with your public production version**), you probably don't want to integrate the whole SDK into your release builds.

Problem is, if your release version doesn't depend on the FAST SDK, you will have to remove all the code from the FAST SDK, like actions and logs for example. 

Since this can be tedious and counterproductive, a better option is to use no-op variants of the libraries. No-op versions have the same method signatures but have empty bodies and don't depend on the core FAST SDK, meaning your app doesn't have to integrate the whole SDK, just an empty shell. It should lighten the weight of your final APK.

    dependencies {
        ...
    
        debugImplementation project("com.toolsfordevs.fast-beta:fast:$version")
    
        // full version on debug build
        debugImplementation project("com.toolsfordevs.fast-beta:actions-no-op:$version")
        // empty shell version on release build that doesn't break your code
        releaseImplementation project("com.toolsfordevs.fast-beta:actions-no-op:$version")
    
        // no code interaction possible with this plugin, so no need for noop
        debugImplementation project(libraries.plugins.crashinfo.crashinfo)
    
        debugImplementation project("com.toolsfordevs.fast-beta:logger:$version")
        releaseImplementation project("com.toolsfordevs.fast-beta:logger-no-op:$version")

        debugImplementation project("com.toolsfordevs.fast-beta:sessionmanager:$version")
        releaseImplementation project("com.toolsfordevs.fast-beta:sessionmanager-no-op:$version")
    }