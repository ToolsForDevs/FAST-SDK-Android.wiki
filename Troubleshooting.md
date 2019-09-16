## I don't see any resources in the resource explorer (or any  resource picker used by any plugin)
That's probably due to the fact that your app's application id and package name are different.

In order for FAST to get the resources from your app, it has to get a reference to the app's R class. Your app's R class is usually in the app's package name scope, but there are a few scenarios when it isn't. 

In those scenarios, and because of the way Android Studio handles things, we can't get a reference to your app's R class, meaning we can't get its resources. In fact, your app's R class is always in the package name you've set. But since Android Studio set the application id as the app's package name at the end of its compilation process, and because there's no way to get a reference to the app's package name (not the application id) from a library, we just get a wrong reference by using what we get, which is the application id.

A few common scenarios :
	• You set up a different application id and package name in your gradle configuration
	• You add a suffix to your gradle variant
	• You add a prefix to your gradle variant

But fear not, we have a solution for you. We would have preferred a transparent solution but as stated above, it seems impossible. 

So, you only have to call `Fast.setPackageName("com.your.packagename")` with the correct package name.

## The back button doesn't close the current FAST tool but simply close the app (or the current activity)
Yikes! Probably because some code of the AndroidX support library is doing weird stuff. Please send us details about which libraries, widgets, and initialization you're doing and we'll try to fix this asap. You can send us details on our public Github repository by filing an issue (please make sure an existing one doesn't already exist in the first place).
