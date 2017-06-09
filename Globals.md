VR Sandbox exposes a few globals that your plugin will use to interact with the game world:

- [game](#game)
- [plugin](#plugin)

# game

The `game` object is used to get, create, and manipulate objects in the game world.

## Methods

### `game.getGameObject(name)` -> [[GameObject]] or nil

Get a [[GameObject]] by its `name` in the scene. Note that GameObjects in the Lua context are more restricted than if you were using C#.

#### Example

```lua
-- Get the GameObject in the scene named "Cube"
local cube = game.getGameObject("Cube")

-- Make sure the cube exists
if cube then
  print(cube.transform)
end
```

### `game.createGameObject(name)` -> [[GameObject]]

Create a [[GameObject]] with the `name` specified. The created GameObject will automatically have the `VRSandboxObject` component added to it, which in turn adds SteamVR's `Interactable`, `Throwable`, and many other useful things. Basically, it is now a normal VR Sandbox object and can be used as such.

#### Example

```lua
local object = game.createGameObject("Empty object")
```

### `game.createPrimitive(name, type)` -> [[GameObject]]

Create a [[GameObject]] and attach to a primitive object of `type`, where `type` is a [PrimitiveType](https://docs.unity3d.com/ScriptReference/PrimitiveType.html). The created GameObject will automatically have the `VRSandboxObject` component added to it, which in turn adds SteamVR's `Interactable`, `Throwable`, and many other useful things. Basically, it is now a normal VR Sandbox object and can be used as such.

#### Example

```lua
local cube = game.createPrimitive("Very nice cube", "Cube")
print(cube.name) -- "Very nice cube"

local sphere = game.createPrimitive("Good sphere", "Sphere")
print(sphere.name) -- "Good sphere"
```

### `game.importModel(modelPath)` -> [[GameObject]]

Import an OBJ model relative to your plugin's directory, attach it to a new [[GameObject]], and return that [[GameObject]].

#### Example

```lua
-- You would have CoolThing.obj in your plugin's directory
local thing = game.importObject("CoolThing.obj")
thing.setScaleFactor(5)
```

## Properties

### `game.plugins` -> List<Plugin>

A list of [[Plugin]] objects.

## Events

### `game.onFrame`

Called every time a frame is rendered. Similar to Unity's [MonoBehaviour.Update](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html) method.

#### Example

```lua
function game.onFrame()
  -- The below code will spam your console
  print("Frame was rendered!")
end
```

# plugin

This is a special object used to set properties about your plugin. You should declare the below properties at the beginning of the file so your plugin loads properly.

## Properties

### `plugin.name` -> string

The name of your plugin.

### `plugin.description` -> string

An extended description of your plugin, describing what it does.

### `plugin.author` -> string

The author of the plugin (you!)

### `plugin.version` -> string

An arbitrary string representing the version of your plugin. I recommend using [semantic versioning](http://semver.org/) to keep track of version numbers.