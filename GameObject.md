A GameObject represents an object in the game world, and has similar properties to Unity's own GameObject.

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

### `GameObject.transform` -> string

A string representation of the GameObject's transform, in the format `{X} {Y} {Z}`.

### `GameObject.transformX` -> float

The object's position relative to the world on the X axis.

### `GameObject.transformY` -> float

The object's position relative to the world on the Y axis.