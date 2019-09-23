If, for any reason, you want to test your app with Proguard enabled, and most importantly minifyEnabled set to true, you will need to add a proguard rule.

So for instance, if you have something like this in your Gradle file:

    android {
        ...
    
        buildTypes {
            release {
                minifyEnabled true
                proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            }
        }
    }

or even Proguard enabled in your debug build like this:

    android {
        ...
    
        buildTypes {
            debug {
                minifyEnabled true
                proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            }
        }
    }

In our example, our proguard configuration file is named `proguard-rules.pro`. In it, we will simply add:

    -keep class com.toolsfordevs.fast.** { *; }

This tells proguard to keep every class from the FAST SDK.

Note that if you're using `no-op` versions of the plugins in your release builds (as you should) when you're using code from FAST in your application, you shouldn't need to add the previous rule for proguard.