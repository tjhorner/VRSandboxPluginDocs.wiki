Some example plugins to get you started.

## Crazy Box

This plugin makes a cube, when picked up, change color and scale every frame. Basically useless, but hilarious. It uses a pre-created GameObject named `Cube`, so make sure you have that in the scene if you want to try this out.

```lua
plugin.name = "Crazy Box"
plugin.description = "This plugin makes a cube, when picked up, change color and scale every frame. Basically useless, but hilarious."
plugin.author = "TJ Horner"
plugin.version = "0.0.1"

function onload()
  local cube = game.getGameObject("Cube")
  cube.name = "Cube BUT WITH LUA"

  print(game.plugins)

  print("Got game object: " .. cube.name)
  print("Is cube throwable? ", cube.isThrowable)
  print(self)

  cube.transformZ = 2

  local beingHeld = false
  
  -- Listen for cube pickup
  function cube.onPickUp()
    beingHeld = true
    cube.setColor(math.random(), math.random(), math.random())
    print("Cube was picked up at " .. cube.transform)
  end

  -- Listen for cube drop
  function cube.onDrop()
    beingHeld = false
    print("Cube was dropped at " .. cube.transform)
  end

  function game.onFrame()
    if beingHeld then
      cube.scaleX = math.random()
      cube.scaleY = math.random()
      cube.scaleZ = math.random()

      cube.setColor(math.random(), math.random(), math.random())
    end
  end
end
```