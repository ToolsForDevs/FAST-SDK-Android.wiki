## Presentation
The Actions Plugin uses the power of Java & Kotlin's lambdas to execute any piece of code whenever and wherever you want.

It's very handy to live edit your UI, to test your network requests, to change configuration variables, …   
Well, there are so many useful scenarios that we can't list them all.

We think that a demonstration is probably the best way to understand the power of this plugin, so please watch the video in the section below.

# UI features
Please watch [this video](https://www.youtube.com/watch?v=F962GEgVUOY)

# Registering builder objects
In order to add actions, you must first register a builder object implementing the interface `ActionsPlugin.Builder`.

Let’s pretend we have a class `SimpleManager`. If we want `SimpleManager` to be able to build actions, we need to register it against the `ActionsPlugin`, as follow:

    class SimpleManager : ActionsPlugin.Builder {
     
        init {
            ActionsPlugin.addBuilder(this)
        }

        @override fun buildFastActions(actions: FastActions) {
            // build your actions here
        }
    }

Here, we can see that our `SimpleManager` class implements the interface `ActionsPlugin.Builder`, as well as its method `buildFastActions()`.

Now, every time you will open the Actions plugin, the `buildFastActions()` method of every object registered against the `ActionsPlugin` will be called.

If you want to add actions in your views, fragments, activities, or any classes linked to the app’s lifecycle, don’t forget to call `ActionsPlugin.removeBuilder()` in order to avoid memory leaks, as well as displaying actions from classes that are no longer active.

For example, for an activity, we would have:

    class SimpleActivity : AppCompatActivity, ActionsPlugin.Builder {
        @override fun onResume() {
            super.onResume()
            // Register here
            ActionsPlugin.addBuilder(this)
        }

        @override fun onPause() {
            super.onPause()
            // Unregister here
            ActionsPlugin.removeBuilder(this)
        }

        @override fun buildFastActions(actions: FastActions) {
            // build your actions here
        }
    }

You should think of unregistering your classes whenever they are no longer in use.

Another way to register a builder is to create an anonymous object, as follows

    class SimpleActivity : AppCompatActivity {

        private val builder = object : ActionsPlugin:Builder {
            @override fun buildFastActions(actions: FastActions) {
                // build your actions here
            }
        }

        @override fun onResume() {
            super.onResume()
            // Register here
            ActionsPlugin.addBuilder(builder)
        }

        @override fun onPause() {
            super.onPause()
            // Unregister here
            ActionsPlugin.removeBuilder(builder)
        }
    }

Once your `buildFastActions()` method is called, you can use the `actions` parameter of type FastActions to create your actions. In the following examples below, the `actions` object will be the parameter of the `buildFastActions()` method.

# Adding actions
You can add various types of actions that will be available in the Actions Plugin.

## Simple action
This is the simplest action you can add. It doesn't require anything but a name and a lambda.

Use the method `actions.simple(name: String, callback: () -> Unit)`. The name is required in order for you to identify your actions in the plugin panel's list.

## Boolean action
This action allows you to pass a boolean to your lambda. The UI will allow you to choose a value (via a Switch) before calling the lambda with the selected value.

    actions.boolean(name: String, callback: (Boolean?) -> Unit, defaultValue: Boolean = false)
    actions.boolean(name: String, callback: (Boolean?) -> Unit, defaultValue: (() -> Boolean?)? = null)

## Number action
This action allows you to pass a number(float, int or long) to your lambda. The UI will allow you to choose a value (via a ProgressBar) before calling the lambda with the selected value.

### Float
    actions.float(name: String, callback: (Float?) -> Unit, defaultValue: (() -> Float?)? = null, min: Float = 0f, max: Float = 100f,  decimalPrecision: Int = 2)
    actions.float(name: String, callback: (Float?) -> Unit, defaultValue: Float?, min: Float = 0f, max: Float = 100f, decimalPrecision: Int = 2)

### Int
    actions.int(name: String, callback: (Int?) -> Unit, defaultValue: (() -> Int?)? = null, min: Int = 0, max: Int = 100)
    actions.int(name: String, callback: (Int?) -> Unit, defaultValue: Int?, min: Int = 0, max: Int = 100)

### Long
    actions.long(name: String, callback: (Long?) -> Unit, defaultValue: (() -> Long?)? = null, min: Long = 0L, max: Long = 100L)
    actions.long(name: String, callback: (Long?) -> Unit, defaultValue: Long?, min: Long = 0L, max: Long = 100L)

The optional min and max parameters allow you to define boundaries for the values that you can choose from in the UI. 

## String action
This action allows you to pass a Number (Float, Int or Long) to your lambda. The UI will allow you to set a string (via an EditText) value before calling the lambda with the selected value.

    actions.string(name: String, callback: (String?) -> Unit, defaultValue: (() -> String?)? = null)
    actions.string(name: String, callback: (String?) -> Unit, defaultValue: String?)

## Single choice action
This action allows you to pass a value to your lambda. The UI will allow you to choose a value (via a Spinner) value before calling the lambda with the selected value.

    <T:Any> actions.singleChoice(name: String, choices: (() -> ArrayMap<T, String>), callback: (T?) -> Unit, defaultValue: (()->T?)? = null)
    <T:Any> actions.singleChoice(name: String, choices: ArrayMap<T, String>, callback: (T?) -> Unit, defaultValue: T? = null)

The choices parameter is an ArrayMap where the key are your values and the values are the labels  
For example:

    val map:ArrayMap<Int, String> = ArrayMap()
    map.put(10, "Select value 10")
    map.put(20, "Select value 20")
    map.put(100, "Select value 100")
    map.put(399, "Select value 399")
    map.put(477, "Select value 477")

## Multichoice action
Same as Single Choice action, except that you will be able to select more than one value at a time.

    <T:Any> actions.multiChoice(name: String, choices: (() -> ArrayMap<T, String>), callback: (List<T>?) -> Unit, defaultValue: (()->List<T>?)? = null) 
    <T:Any> actions.multiChoice(name: String, choices: ArrayMap<T, String>, callback: (List<T>?) -> Unit, defaultValue: List<T>? = null)

## Multi-action
This action allows you to make a mix of the previous one, and send several different values to your lambda.

    <T:Any> actions.combo(name: String, actions: List<MultiAction.ActionItem>, callback: (List<Any?>?) -> Unit)
    <T:Any> actions.combo(name: String, actions: (() -> List<MultiAction.ActionItem>?)? = null, callback: (List<Any?>?) -> Unit)

Example  

    val list = arrayListOf<MultiAction.ActionItem>()
    list.add(ComboAction.ActionItem("Translation X", IntAction()))
    list.add(ComboAction.ActionItem("Translation Y", FloatAction()))
    list.add(ComboAction.ActionItem("Center view", BooleanAction()))
    list.add(ComboAction.ActionItem("Hello translation", SingleChoiceAction(ArrayMap<Int, String>().apply {
                put(0, "Hello")
                put(1, "Bonjour")
                put(2, "Bonjourno")
                put(3, "Hola")
                put(4, "Konnichiwa")
            }, 2)))
    actilistons.add(ComboAction.ActionItem("Label for view", StringAction()))

    actions.combo("Multi action", list, { values -> doSomethingWithValues(values) })


# Shortcuts
None (yet).

# Extending Actions
You can create your own Action classes by extending _CustomAction_. It can be useful when you need to get a reference to a variable for example, or if you want to reuse some piece of code in various parts of your app.

    <T:Any> actions.custom(custom: CustomAction<T>)

Example  

    class RotateViewAction(view: View) : CustomAction<Float>("Rotate view", AngleAction(), { value -> view.rotation = value!!})

    actions.custom(RotateViewAction(myView))

You can also extend any of the base actions classes
* Action
* BooleanAction
* FloatAction
* IntAction
* LongAction
* SimpleCustomAction
* MultiChoiceAction
* StringAction
* ComboAction

A few custom actions classes are already included in the Actions Plugin  

    class AlphaAction(defaultValue:(() -> Float?)? = null) : FloatAction(defaultValue, 0f, 1f, 2)  
    {  
        constructor(defaultValue: Float?) : this({ defaultValue })  
    }  

    class AngleAction(defaultValue:(() -> Float?)? = null) : FloatAction(defaultValue, 0f, 359.99f, 2)  
    {  
        constructor(defaultValue: Float?) : this({ defaultValue })  
    }

The base action class such as `IntAction` are all extending from `Action<T>`. You can create actions with your custom action extending any of the base actions with the method:

    <T : Any> action.action(name: String, action: Action<T>, callback: (value: T?) -> Unit)


