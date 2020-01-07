# Registering builder objects
In order to add actions, you must first register a builder object implementing the interface `SessionManagerPlugin.Builder`.

Let’s pretend we have a class `SimpleManager`. If we want `SimpleManager` to be able to build actions, we need to register it against the `SessionManagerPlugin`, as follow:

    class SimpleManager : SessionManagerPlugin.Builder {
     
        init {
            SessionManagerPlugin.addBuilder(this)
        }

        @override fun buildFastSession(actions: FastSession) {
            // build your actions here
        }
    }

Here, we can see that our `SimpleManager` class implements the interface `SessionManagerPlugin.Builder`, as well as its method `buildFastSession()`.

Now, every time you will open the Actions plugin, the `buildFastSession()` method of every object registered against the `SessionManagerPlugin` will be called.

If you want to add actions in your views, fragments, activities, or any classes linked to the app’s lifecycle, don’t forget to call `SessionManagerPlugin.removeBuilder()` in order to avoid memory leaks, as well as displaying actions from classes that are no longer active.

For example, for an activity, we would have:

    class SimpleActivity : AppCompatActivity, SessionManagerPlugin.Builder {
        @override fun onResume() {
            super.onResume()
            // Register here
            SessionManagerPlugin.addBuilder(this)
        }

        @override fun onPause() {
            super.onPause()
            // Unregister here
            SessionManagerPlugin.removeBuilder(this)
        }

        @override fun buildFastSession(actions: FastSession) {
            // build your actions here
        }
    }

You should think of unregistering your classes whenever they are no longer in use.

Another way to register a builder is to create an anonymous object, as follows

    class SimpleActivity : AppCompatActivity {

        private val builder = object : SessionManagerPlugin:Builder {
            @override fun buildFastSession(actions: FastSession) {
                // build your actions here
            }
        }

        @override fun onResume() {
            super.onResume()
            // Register here
            SessionManagerPlugin.addBuilder(builder)
        }

        @override fun onPause() {
            super.onPause()
            // Unregister here
            SessionManagerPlugin.removeBuilder(builder)
        }
    }

Once your `buildFastSession()` method is called, you can use the `actions` parameter of type FastSession to create your actions. In the following examples below, the `actions` object will be the parameter of the `buildFastSession()` method.