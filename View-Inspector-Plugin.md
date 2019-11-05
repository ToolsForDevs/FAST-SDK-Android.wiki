# Presentation
The View Inspector plugin allows you to see and edit any property from any view in your layout, directly in live from your app.

# UI features
Please watch [this video](https://www.youtube.com/watch?v=urumZQpa83I)

# Shortcuts
None (yet)

# Support your own custom view
If you have some custom views and you'd like to take advantage of the View Inspector to either check or live edit your custom properties, well, you can!

If you don't have complex properties, you won't have to do much work. Otherwise, you might have to do some extra code. Let's get started.

First, you need to add a dependency to your gradle config file:

    implementation "com.toolsfordevs.fast:view-inspector-ext:$version"

Notice the "ext" part. Every plugin offering any extension provide an "ext" library that provides all the necessary class to add new features.

Now, you have to create one class per custom view. This class must extend `ViewPropertyHolder`.

Here's an example for an imaginary custom view named MyCustomView

    class MyCustomViewProperties : ViewPropertyHolder(MyCustomView::class.java)

Notice that we are passing to the superclass constructor the java class of the custom view we want to support.

Now, in the init block, we will make one call to the `add()` method per custom property.
Here's the signature of the add method:

    add(category: String, property: ViewProperty<*, *>)

The first parameter is the category of the property. You can use a custom category or use constants from the class `PropertyCategory`, which are:
* UNDEFINED
* ACCESSIBILITY
* COMMON
* DRAWING
* FOCUS
* LAYOUT
* LAYOUT
* MEASUREMENT
* METHODS
* SCROLLING
* TEXT

The category is used to group the properties in the view inspector's properties panel.

The second parameter is the most important and is where the magic happens. You must provide an object of type ViewProperty. Here are the available objects:  
`BitwiseMultiChoiceProperty`	For properties requiring an association of flags  
`BooleanProperty`	For properties of type Boolean  
`ColorProperty`	For properties requiring a color int  
`ColorStateListProperty`	For properties requiring a ColorStateList object  
`ColorTintModeProperty`	For properties requiring a PorterDuff Mode (API < 29)  
`DimensionFloatRangeProperty`	For properties requiring a Float complex dimension (e.g. pixels, dp, sp, …)  
`DimensionIntRangeProperty`	For properties requiring an Int complex dimension (e.g. pixels, dp, sp, …)  
`DrawableProperty`	For properties requiring an a drawable  
`FloatProperty`	For properties of type Float  
`IntProperty`	For properties of type Int  
`LayoutParamWHProperty`	For setting up either the width or height of a view  
`LongProperty`	For properties of type Long  
`MultiChoiceProperty` (abstract)	For properties providing several options (and allowing several of them)  
`SingleChoiceProperty` (abstract)	For properties providing several options (but needing only one of them)  
`StringProperty`	For properties of type String  

By adding a dependency to the _androidframework _module (_com.toolsfordevs.fast:view-inspector-module-androiframework:1.0.0_), you will also get access to the following classes. Don't worry adding yet another dependency, the view inspector is already depending on those two modules (_ext _and _androidframework_) anyway.

`AlphaProperty`	For properties requiring a float alpha value (between 0f and 1f)  
`AlphaIntProperty`	For properties requiring an int alpha value (between 0 and 255)  
`AngleProperty`	For properties requiring a float angle value (between 0f and 360f)  
`AngleIntProperty`	For properties requiring an int angle value (between 0 and 360)  
`GravityProperty`	For properties requiring a Gravity flags association (from the android.view.Gravity class)  
`IdProperty`	For properties requiring an Int id (from R.id)  
`MarginProperty`	For setting one of the view margins  


Alright, let's see a more real example. Let's say your custom view is defined as following:

    class MyCustomView(context:Context) : FrameLayout(context) {
        var maxCols:Int = 2
        var label:String = ""
        var currentAngle:Float = 90f
        var colWidth:Int = Dimens.dp(120) // value in pixels for 120dp
        var headerColor:Int = Color.RED
        var headerType:Int = FIXED
         private var _showHeader:Boolean = true
        
        fun setShowHeader(show:Boolean) {
            _showHeader = show
        }
    
        fun isHeaderShown():Boolean{
            return _showHeader
        }
    
        companion object {
            const val FIXED = 0
            const val SCROLLABLE = 1
            const val BOTH = 2
        }

        // The rest of your code
    }

Here's what our ViewPropertyHolder class would look like:

    class MyCustomViewProperties : ViewPropertyHolder(MyCustomView::class.java) {
        init {
            add(PropertyCategory.COMMON, IntRangeProperty(MyCustomView::maxCols, min = 1, max = 5))
            add(PropertyCategory.COMMON, StringProperty(MyCustomView::label))
            add(PropertyCategory.COMMON, AngleProperty(MyCustomView::currentAngle))
            add(PropertyCategory.COMMON, DimensionIntRangeProperty(MyCustomView::colWidth))
            add(PropertyCategory.COMMON, ColorProperty(MyCustomView::headerColor))
            add(PropertyCategory.COMMON, HeaderTypeProperty())
            add(PropertyCategory.COMMON, BooleanProperty(MyCustomView::isHeaderShown, MyCustomView::setShowHeader))
        }
    
        class HeaderTypeProperty : SingleChoiceProperty<MyCustomView, Int>(MyCustomView::headerType)
        {
            override fun defineKeyValues(map: ArrayMap<Int, String>)
            {
                map.put(0, "FIXED")
                map.put(1, "SCROLLABLE")
                map.put(2, "BOTH")
            }
        }
    }

As you can see, it's not that hard to support a custom view. If your class is written in Java, you will have to pass two method references as parameters (the getter and setter methods), as for the header variable in this example : 

    BooleanProperty(MyCustomView::isHeaderShown, MyCustomView::setShowHeader))

Kotlin variables are a little bit easier since you only need to set one `KMutableProperty` (like `MyCustomView::maxCols` for example) as parameter, whereas you need two method references (`MyCustomView::setShowHeader` and `MyCustomView::isHeaderShown`) in Java (or in Kotlin too if you have getter and setter methods).

Now, there is a last step to do, which is to create a module.
You simply need to create a class extending `ViewInspectorModule`, annotated with the `FastIncludeModule` annotation.

Example:

    @FastIncludeModule
    class MyCustomModule : ViewInspectorModule("MyCustomModule") {
        override fun initialize() {
		addWidget(MyCustomViewProperties())
		// You can add your other custom views
        }
	
	override fun onApplicationCreated(context: Context) {
	        // do nothing if you don't need to
        }
    }

A few things to note
In our example, our custom view extends FrameLayout which itself extends ViewGroup which extends View.
As you can see, we didn't added custom code from the superclasses properties, like isEnabled, elevation, gravity fro example.

All these properties are already handled by the core framework in the View Inspector Plugin, you don't need to read them for every custom view, which saves you a lot of work! Imagine having to add for every custom view the code needed for the ~85 properties of the sole android.view.View class alone, wouldn't be much fun…

