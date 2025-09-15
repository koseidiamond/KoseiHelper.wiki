# Important note: these are private attributes for now. Please wait a bit until the helper is updated to use them.


> [!TIP]
**If you aren't familiar with decal registry, please refer to the wiki page [here](https://github.com/EverestAPI/Resources/wiki/Decal-Registry)**.

### How to use

In order to use these decal registry attributes, you need to have [Kosei Helper](https://gamebanana.com/mods/556401) installed.<br>
Apart from that, they don't require anything to set up, and can be used like vanilla attributes.<br>
Map editors can't detect custom decal registry attributes, so remember to manually add this helper as a dependency.

### Attribute stacking

Most attributes can be used with others, and can be applied to a decal multiple times with different variables.<br>
If you find an interaction that doesn't work, contact me *(@koseidiamond)* on Discord.

# Decal Registry Attributes

## Kill (koseihelper.kill)

Creates a hitbox that kills the player upon contact.

**Variables:**

* `offsetX` and `offsetY` - Can be used to define a starting offset. **Default values**: 0.
* `width` and `height` - The width and height of the killbox. **Default values**: 8.

<details>
  <summary>Examples</summary>
  <pre>

  <koseihelper.kill offsetX="0" offsetY="8" width="16" height="16"/>
  </pre>
</details>

## Fractal (koseihelper.fractal)

Generates multiple children around the parent, creating different geometric shapes in the form of a [fractal](https://en.wikipedia.org/wiki/Fractal).

**Variables:**

* `depth` - How many recursive layers of children should be spawned. **Default value**: 1.
* `scaleFactor` - The multiplier applied to each child's size relative to its parent. For example, 0.5 halves the scale with each layer. **Default value**: 0.5.
* `angle` - The angle step (in degrees) between each child, around the parent. Used to distribute children in certain patterns. **Default value**: 90.
* `offsetX` and `offsetY` - The offset for each child relative to its parent, before rotation. Controls the distance from the parent. **Default value**: 12, 0.
* `childCount` - How many children each parent can have. **Default value**: 8.
* `randomizeRotation` - Whether each child should inherit the parent's rotation or have a randomized rotation. **Default value**: false.

<details>
  <summary>Examples</summary>
  <pre>

  <koseihelper.fractal depth="3" scaleFactor="0.75"/>
  <koseihelper.fractal depth="5" randomizeRotation="true" childCount="10"/>
  <koseihelper.fractal depth="6" angle="30" offsetY="12" childCount="1"/>
  </pre>
</details>

## Moving (koseihelper.moving)

Moves the position of the decal, linearly or with wind, and optionally colliding with solids.

**Variables:**

* `xSpeed` and `ySpeed` - Determine how fast the decal moves in a certain (or both) axis. **Default values**: 0.
* `collideWithSolids` - Whether the decal should stop moving if it detects a solid in front of its path. **Default value**: false.
* `offsetX`, `offsetY`, `width` and `height` - If `collideWithSolids` is true, this determines the collision for solid detection. **Default values**: 0, 0, 8, 8.
* `moveWithWind` - Whether the decal should move with the wind. The final speed is the `xSpeed` and `ySpeed` multiplied by the wind. **Default value**: false.

<details>
  <summary>Examples</summary>
  <pre>

  <koseihelper.moving ySpeed="1"/>
  <koseihelper.moving xSpeed="1" moveWithWind="true"/>
  <koseihelper.moving ySpeed="-1" collideWithSolids="true" width="16" height="16" offsetX="-8" offsetY="-8"/>
  </pre>
</details>
