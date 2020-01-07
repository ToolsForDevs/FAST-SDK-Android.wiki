FAST do not need to be initialized!! FAST takes care automatically of setting up the default plugins and modules you have configured in your gradle file.

It doesn't mean you can't customize it.

Each plugin can be customized via static methods. Please refer to each plugin dedicated wiki page for the list of available options.

# FAST global options
Here are the available options

## Fast.setPackageName("com.your.package")
If your gradle config set up a different application id and package name, FAST won't be able to access your app's R class, meaning the various resource pickers used in the plugins will be empty.
In order to avoid that, you can set up the right package name by informing FAST of your app's package name.
More information about [this issue here](https://github.com/ToolsForDevs/FAST-Android/wiki/Troubleshooting#i-dont-see-any-resources-in-the-resource-explorer-or-any--resource-picker-used-by-any-plugin).

## Disable open via shaking
Coming soon