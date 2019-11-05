## Presentation
The Actions Plugin uses the power of Java & Kotlin's lambdas to execute any piece of code whenever and wherever you want.

It's very handy to live edit your UI, to test your network requests, to change configuration variables, …   
Well, there are so many useful scenarios that we can't list them all.

We think that a demonstration is probably the best way to understand the power of this plugin, so please watch the video in the section below.

# UI features
Please watch [this video](https://www.youtube.com/watch?v=F962GEgVUOY)

# The ActionScope object
In order to add actions, you must first decide of the scope of your action(s). There are 3 ways to get an ActionScope object:
* `ActionScope.global()`: actions that can be executed anywhere in your app
* `ActionScope.activity()`: actions that can be executed in your current activity (at the time you create your action)
* `ActionScope.local(scope:Any)`: actions that can be executed as long as the provided object exist

When you open the action panel in your app, only actions associated to valid scopes will be shown. For instance, for each created action:
* `ActionScope.global()`: always shown
* `ActionScope.activity()`: shown only if current activity is the same activity at the time of the creation of the action
* `ActionScope.local(scope:Any)`: shown only if the provided scope object is alive

Once you have your ActionScope object, you can create actions by using ActionScope’s methods. In the following example below, the `actionScope` object will be the result of one of the three static methods mentioned above.

# Adding actions
You can add various types of actions that will be available in the Actions Plugin.

## Simple action
This is the simplest action you can add. It doesn't require anything but a name and a lambda.

Use the method `actionScope.simple(name: String, callback: () -> Unit)`. The name is required in order for you to identify your actions in the plugin panel's list.

## Boolean action
This action allows you to pass a boolean to your lambda. The UI will allow you to choose a value (via a Switch) before calling the lambda with the selected value.

    actionsScope.boolean(name: String, callback: (Boolean?) -> Unit, defaultValue: Boolean = false)
    actionsScope.boolean(name: String, callback: (Boolean?) -> Unit, defaultValue: (() -> Boolean?)? = null)

## Number action
This action allows you to pass a number(float, int or long) to your lambda. The UI will allow you to choose a value (via a ProgressBar) before calling the lambda with the selected value.

### Float
    actionsScope.float(name: String, callback: (Float?) -> Unit, defaultValue: (() -> Float?)? = null, min: Float = 0f, max: Float = 100f,  decimalPrecision: Int = 2)
    actionsScope.float(name: String, callback: (Float?) -> Unit, defaultValue: Float?, min: Float = 0f, max: Float = 100f, decimalPrecision: Int = 2)

### Int
    actionsScope.int(name: String, callback: (Int?) -> Unit, defaultValue: (() -> Int?)? = null, min: Int = 0, max: Int = 100)
    actionsScope.int(name: String, callback: (Int?) -> Unit, defaultValue: Int?, min: Int = 0, max: Int = 100)

### Long
    actionsScope.long(name: String, callback: (Long?) -> Unit, defaultValue: (() -> Long?)? = null, min: Long = 0L, max: Long = 100L)
    actionsScope.long(name: String, callback: (Long?) -> Unit, defaultValue: Long?, min: Long = 0L, max: Long = 100L)

The optional min and max parameters allow you to define boundaries for the values that you can choose from in the UI. 

## String action
This action allows you to pass a Number (Float, Int or Long) to your lambda. The UI will allow you to set a string (via an EditText) value before calling the lambda with the selected value.

    actionsScope.string(name: String, callback: (String?) -> Unit, defaultValue: (() -> String?)? = null)
    actionsScope.string(name: String, callback: (String?) -> Unit, defaultValue: String?)

## Single choice action
This action allows you to pass a value to your lambda. The UI will allow you to choose a value (via a Spinner) value before calling the lambda with the selected value.

    <T:Any> actionsScope.singleChoice(name: String, choices: (() -> ArrayMap<T, String>), callback: (T?) -> Unit, defaultValue: (()->T?)? = null)
    <T:Any> actionsScope.singleChoice(name: String, choices: ArrayMap<T, String>, callback: (T?) -> Unit, defaultValue: T? = null)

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

    <T:Any> actionsScope.multiChoice(name: String, choices: (() -> ArrayMap<T, String>), callback: (List<T>?) -> Unit, defaultValue: (()->List<T>?)? = null) 
    <T:Any> actionsScope.multiChoice(name: String, choices: ArrayMap<T, String>, callback: (List<T>?) -> Unit, defaultValue: List<T>? = null)

## Multi-action
This action allows you to make a mix of the previous one, and send several different values to your lambda.

    <T:Any> actionsScope.combo(name: String, actions: List<MultiAction.ActionItem>, callback: (List<Any?>?) -> Unit)
    <T:Any> actionsScope.combo(name: String, actions: (() -> List<MultiAction.ActionItem>?)? = null, callback: (List<Any?>?) -> Unit)

Example  

    val actions = arrayListOf<MultiAction.ActionItem>()
    actions.add(ComboAction.ActionItem("Translation X", IntAction()))
    actions.add(ComboAction.ActionItem("Translation Y", FloatAction()))
    actions.add(ComboAction.ActionItem("Center view", BooleanAction()))
    actions.add(ComboAction.ActionItem("Hello translation", SingleChoiceAction(ArrayMap<Int, String>().apply {
                put(0, "Hello")
                put(1, "Bonjour")
                put(2, "Bonjourno")
                put(3, "Hola")
                put(4, "Konnichiwa")
            }, 2)))
    actions.add(ComboAction.ActionItem("Label for view", StringAction()))

    actionsScope.combo("Multi action", actions, { values -> doSomethingWithValues(values) })


# Shortcuts
None (yet).

# Extending Actions
You can create your own Action classes by extending _CustomAction_. It can be useful when you need to get a reference to a variable for example, or if you want to reuse some piece of code in various parts of your app.

    <T:Any> actionsScope.custom(custom: CustomAction<T>)

Example  

    class RotateViewAction(view: View) : CustomAction<Float>("Rotate view", AngleAction(), { value -> view.rotation = value!!})

    actionsScope.custom(RotateViewAction(myView))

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

    <T : Any> actionScope.action(name: String, action: Action<T>, callback: (value: T?) -> Unit)


