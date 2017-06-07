A GameObject represents an object in the game world, and has similar properties to Unity's own GameObject. To get or create a game object, check out the [[game|Globals#game]] global and its `getGameObject`/`createGameObject` methods.

## Methods

### `GameObject.setColor(r, g, b)` -> void

Set the color of the GameObject's [Material](https://docs.unity3d.com/ScriptReference/Material.html). `r`, `g`, and `b` are all values from 0 to 1.

#### Example

```lua
-- Create a cube
local cube = game.createPrimitive("Colorful cube", "Cube")

-- On every frame...
function game.onFrame()
  -- Set the cube's color to a random color
  cube.setColor(math.random(), math.random(), math.random())
end
```

### `GameObject.setColor(r, g, b, a)` -> void

Exactly the same as `setColor(r, g, b)` except with an alpha layer value.

## Properties

### `GameObject.name` -> string

The GameObject's name.

### `GameObject.color` -> float[]

The GameObject's color, represented by four floats (r, g, b, a) from 0 to 1.

### `GameObject.transform` -> string

A string representation of the GameObject's transform, in the format `{X} {Y} {Z}`.

### `GameObject.transformX` -> float

The object's position relative to the world on the X axis.

### `GameObject.transformY` -> float

The object's position relative to the world on the Y axis.

### `GameObject.transformZ` -> float

The object's position relative to the world on the Z axis.

### `GameObject.scaleX` -> float

The object's scale on the X axis.

### `GameObject.scaleY` -> float

The object's scale on the Y axis.

### `GameObject.scaleZ` -> float

The object's scale on the Z axis.

## Events

### `GameObject.onPickUp`

Fired when the GameObject is picked up by the player.

### `GameObject.onDrop`

Fired when the player drops the GameObject.