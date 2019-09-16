Fast do not need to be initialized!! Fast takes care automatically of setting up the default plugins and modules you have configured in your gradle file.

It doesn't mean you can't customize it.

Each plugin can be customized via static methods. Please refer to each plugin dedicated wiki page for the list of available options.

# Fast global options
Here are the available options

## setPackageName("com.your.package")
If your gradle config set up a different application id and package name, Fast won't be able to access your app's R class, meaning the various resource pickers used in the plugins will be empty.
In order to avoid that, you can set up the right package name by informing Fast of your app's package name.
More information about this issue here (=> Troubleeshooting, empty resource explorer)

## Disable open via shaking
Coming soon