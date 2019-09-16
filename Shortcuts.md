If you're using an emulator or a screen mirroring app (like [Vysor](https://www.vysor.io/) for example) that supports keyboard key forwarding, you can control FAST via keyboard shortcuts from your computer. 

**Uppercase letters** are used for opening **plugins**.
**Lowercase letters** are used insides plugins for accessing **specific features**.

Please refers to each plugin dedicated wiki page for information about available shortcuts.

Here's the list for plugins :  
A : Actions  
C : CrashPanel (makes a crash and then display crash panel)  
F : Launch Fast, e.g the plugin selector  
L : Logger  
O : Overlay  
R : Resource Explorer  
V : View Inspector  

If you're not happy with the default key binding, you can customize each plugin's shortcut. Each plugin has a static method named `setHotkey` where you can define the custom letter by providing a constant of the class `android.view.KeyEvent`. 

For example, if you want to open the Actions plugin by typing "W" on your keyboard, you can call 

    ActionsPlugin.setHotkey(KeyEvent.KEYCODE_W)

ideally in your application class or in your MainActivity's onCreate() method.

Make sure that you don't set the same shortcut for more than one plugin to avoid weird behaviors.


