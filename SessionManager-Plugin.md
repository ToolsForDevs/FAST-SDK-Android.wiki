## Presentation
The SessionManager allows you to quickly the state of your "global" or "session" variables. Think of it as an easy way to play god and check that everything’s good under the hood.

You can add whatever variable you want. For example, you can add variables about your current user, about the server’s configuration, the database state, etc...

# UI
![The Session Manager in action](/assets/images/session_manager.jpg)

# Registering builder objects
In order to add actions, you must first register a builder object implementing the interface `SessionManagerPlugin.Builder`.

Let’s pretend we have a class `SimpleManager`. If we want `SimpleManager` to be able to build actions, we need to register it against the `SessionManagerPlugin`, as follow:

    class SimpleManager : SessionManagerPlugin.Builder {
     
        init {
            SessionManagerPlugin.addBuilder(this)
        }

        @override fun buildFastSession(session: FastSession) {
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

        @override fun buildFastSession(session: FastSession) {
            // build your actions here
        }
    }

You should think of unregistering your classes whenever they are no longer in use.

Another way to register a builder is to create an anonymous object, as follows

    class SimpleActivity : AppCompatActivity {

        private val builder = object : SessionManagerPlugin:Builder {
            @override fun buildFastSession(session: FastSession) {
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

# Adding variables
The FastSession object contains only one method, `fun add(category: String, name: String, value: String)`, that you will use to add your variables.

The method’s parameters are pretty straightforward.

The `category` parameter will define in which tab your variable will be displayed. Please use unique strings, they will serve as each tab’s label.

For example, if you want a tab named "Server", you should do something like this:

    @override fun buildFastSession(session: FastSession) 
          session.add("Server", "url", url) // url is a string variable containing the actual url value
          session.add("Server", "api token", apiToken) // apiToken is a string variable containing the actual api token value
    }

You should have understood now that the `name` parameter is the label of the value, and the `value` parameter is the actual value.

If you want two tabs, "Server" and "User", you can do something like this:

    @override fun buildFastSession(session: FastSession) 
          session.add("Server", "url", url) // url is a string variable containing the actual url value
          session.add("Server", "api token", apiToken) // apiToken is a string variable containing the actual api token value

          session.add("User", "name", name) // name is a string variable containing the actual user name value
          session.add("User", "id", id) // id is a string variable containing the actual user id value
    }