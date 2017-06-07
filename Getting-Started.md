Welcome to the VR Sandbox plugin getting started guide! This guide will have you set up with a simple plugin in minutes. To create your plugin, go to the game's plugin directory (usually `C:\Program Files (x86)\Steam\steamapps\common\VR Sandbox\plugins`) and create a directory in there named whatever you want. This will store all of your plugin files.

Inside of the directory you created (for the sake of brevity, let's call it "CoolPlugin"), make a file titled `main.lua`. This is _crucial_ for your plugin to load properly, as this is the file that VR Sandbox will attempt to load when initiating plugins, and will fail if it can't find this file. Inside of the file, write this code:

```lua
-- Set plugin details
plugin.name = "My First Plugin"
plugin.description = "This is my first VR Sandbox plugin!"
plugin.author = "(your name here)"
plugin.version = "0.0.1"

-- Plugin load
function onload()
  print("The plugin is loaded!")
end
```

There are essentially two parts to a plugin file: where you define the plugin info, and where you write the actual code. Notice how our code is written inside of the `onload` function instead of just in the root scope. This function is also _super duper critical_ to loading your plugin properly, as this is what VR Sandbox will attempt to call when your plugin is fully loaded into the game. If it's not found, your plugin is forcefully unloaded.

...and that's how you write a simple plugin! For more examples, visit the [[Examples]] page.