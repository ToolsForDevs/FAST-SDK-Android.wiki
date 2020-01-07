# Presentation

The Logger plugin comes as a replacement of the ( very limited and buggy) Android Studio's Logcat.

It allows you to see in-app only the logs sent to the Logger plugin, meaning that you won't see any weird logs from some "core" android kernel or library, or some hardware logs even though you selected the "show only selected application" filter in Logcat.

The Logger plugin isn't retrieving the logs you're sending to the Logcat via the usual `Log.d()`, `Log.i()`, … methods. It's a completely separate process.

## UI features
[View screenshot](../blob/master/assets/images/logger.jpg)

# Sending logs to the Logger plugin
## Basic log message
The simplest way to send a log to the Logger Plugin is to use the method  

    fun flog(message:String, tag:String? = null). 

It can though as the same as the `Log.d()` method, except that the Tag is optional and the priority is "default" and not "debug".

## Logging a variable
The Logger Plugin allows you to log a variable, like you would do with the Logcat, except that you don't need to convert it to a string. 

One of the big advantages of the Logger Plugin is its _LogFormatters_. Let's take a quick example. Let's say you want to log an IntArray variable. You would expect in the Logcat to see a string formatted message describing all the values contained in the array. But that's what you will end with in the Logcat:  

    [I@7db22aa

Nice huh? Well the Logger wants to make thing easier for you. The Logger includes an _Arrayformatter_ (which implements LogFormatter) and will automatically ask this formatter to display the array as a more human reading string. Here's what you will get for the same array with the Logger:

    Int[]
    0 -> 12
    1 -> 852
    2 -> 96786
    3 -> -589

How's that? Much better, isn't it?

The Logger plugin includes several LogFormatters by default that will provide human reading strings for the most common classes like Arrays, Iterables, Collections, Maps, JSON, Dates, Rect, RectF.

Fortunately, you can also add your own formatters to describe your own custom objects. See "Extending the Logger Plugin" section below for more information about this.

So, to simply log a variable, you can use the method  

    fun flog(data:Any?, tag:String? = null, formatter: LogFormatter? = null)  

It's almost the same as the previous, simpler method (same name, different signature). Again, the tag is optional, and you can provide a custom LogFormatter if you want to.

## Log Batch
Sometimes, you simply want to send a batch of variables as separate logs instead of calling several times the log method. Well, we thought about that too.
Simply call  

    fun flog(vararg data: Any?, startNewSession:Boolean = false, sessionName:String = "")  

with any numbers of variables, even if they're a mix between strings, Ints, Custom Objects, nulls or anything really.
This method just make a loop to call `flog(data:Any?, tag:String? = null, formatter: LogFormatter? = null)` with a null tag and null formatter.

If you'd like to group those log in a session (see section below for more information about sessions), you can set _startNewSession_ as true and optionally provide a name for _sessionName_. 

## Raw value
If you want to log a variable but want to see the default toString() value instead of the potential string returned by the associated LogFormatter, just call  

    fun flogRaw(data:Any?, tag:String? = null)  

Again, the tag is optional.

## Grouping Logs by Session
Are you lost in your logs? Fear no more, sessions are here to help!

Sessions are a way to visually group your logs, so that you know where they start and where they end. Let's says you have a long method and you're putting several logs inside this method. Let's say that you are calling this method in a loop.

Using the logcat, you would need to add several additional calls to the `Log.d()` method at the start and the end of the method in order to separate the logs from each other.  
  
For example  

    Log.d("TAG", "###### STARTING method XXX #####")
    //… your various logs
    Log.d("TAG", "###### ENDING method XXX #####")

Not super nice.

The Logger plugin provides and easy solution to do just that with sessions. Here are the two key methods:

    flogStartSession(name:String = "", color:Int = FastColor.colorAccent)
    flogStopSession()

You can start a session with `flogStartSession()`. You can optionally give it a name and define a custom color if you'd like to. Then simply end your session with `flogStopSession()`.

Any call to `flogStartSession()` will automatically call `flogStopSession()` if the previous session hasn't been stopped.

## Log Priorities
The same way the LogCat provides several methods for multiple priority levels, the Logger plugin offers several methods for the following levels:

### Debug

    flogD(message:String, tag:String? = null)
    flogD(data:Any?, tag:String? = null, formatter: LogFormatter? = null)
    flogRawD(data:Any?, tag:String? = null)

### Info

    flogI(message:String, tag:String? = null)
    flogI(data:Any?, tag:String? = null, formatter: LogFormatter? = null)
    flogRawI(data:Any?, tag:String? = null)

### Warning

    flogW(message:String, tag:String? = null)
    flogW(data:Any?, tag:String? = null, formatter: LogFormatter? = null)
    flogRawW(data:Any?, tag:String? = null)

### Error

    flogE(message:String, tag:String? = null)
    flogE(data:Any?, tag:String? = null, formatter: LogFormatter? = null)
    flogRawE(data:Any?, tag:String? = null)

### WTF

    flogWTF(message:String, tag:String? = null)
    flogWTF(data:Any?, tag:String? = null, formatter: LogFormatter? = null)
    flogRawWTF(data:Any?, tag:String? = null)


## Customizing the default colors
Each log priority (default, debug, info, warning, error, wtf) is associated to a color by default. For example, debug is green and info is blue. It allows you to quickly see what priority is associated with each log.

If you're not happy with the default colors, you can customize them with the following methods:

	• LoggerPlugin.setColorDebug(color)
	• LoggerPlugin.setColorInfo(color)
	• LoggerPlugin.setColorWarning(color)
	• LoggerPlugin.setColorError(color)
	• LoggerPlugin.setColorWTF(color)

Where the color parameter in an Int representing a color (not a color resource id).

## Sending logs to the Logcat
If you want to send a copy of the logs to the Logcat, you can call the method `LoggerPlugin.setEnableSendToLogcat(true)`. By default, logs are not sent to the Logcat.  
If you want to disable this feature afterward, just call the same method with `false` as argument.

## Filtering the stack trace
The Logger Plugin offers you the possibility to see the stack trace for each log call. If for some reason, you'd like to hide some method calls in the stacktrace, you can do so with two methods:  

    // Any method call from any of the (fully qualified) class names 
    // in parameter won't be shown in the stack trace
    LoggerPlugin.excludeClassesFromStacktrace(vararg classnames:String)

    // Any method call from any class from the (fully qualified) packages 
    // in parameter won't be shown in the stack trace
    LoggerPlugin.excludePackagesFromStacktrace(vararg packages:String)

Ex: 

    LoggerPlugin.excludeClassesFromStacktrace("android.view.View", "com.company.mySuperClass")
    LoggerPlugin.excludePackagesFromStacktrace("android.view", "com.company.mypackage")

## Shortcuts
None (yet).



## Extending the Logger
Coming soon

### Plug in another logging library
Coming soon
