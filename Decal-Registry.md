> [!TIP]
**If you aren't familiar with decal registry, please refer to the wiki page [here](https://github.com/EverestAPI/Resources/wiki/Decal-Registry)**.


# How to use

In order to use these decal registry attributes, you need to have [Kosei Helper](https://gamebanana.com/mods/556401) installed.<br>
Apart from that, they don't require anything to set up, and can be used like vanilla attributes.<br>
Map editors can't detect custom decal registry attributes, so remember to manually add this helper as a dependency.

### Attribute notes

Most attributes can be used with others, and can be applied to a decal multiple times with different variables.<br>
All attributes have a `flag` variable. They will only be active while the flag is true (or if no flag is specified).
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

## Moving (koseihelper.moving)

Moves the position of the decal, linearly or with wind, and optionally colliding with solids.

**Variables:**

* `xSpeed` and `ySpeed` - Determine how fast the decal moves in a certain (or both) axis. **Default values**: 0.
* `collideWithSolids` - Whether the decal should stop moving if it detects a solid in front of its path. **Default value**: false.
* `offsetX`, `offsetY`, `width` and `height` - If `collideWithSolids` is true, this determines the collision for solid detection. **Default values**: 0, 0, 8, 8.
* `moveWithWind` - Whether the decal should move with the wind. The final speed is the `xSpeed` and `ySpeed` multiplied by the wind. **Default value**: false.
* `flipFlag` - Whether the direction should be reverted when a flag becomes true, allowing going back (or even cycles). **Default value**: false.

<details>
  <summary>Examples</summary>
  <pre>

  <koseihelper.moving xSpeed="1" flipFlag="goingLeft"/>
  <koseihelper.moving xSpeed="1" moveWithWind="true"/>
  <koseihelper.moving ySpeed="-1" collideWithSolids="true" width="16" height="16" offsetX="-8" offsetY="-8"/>
  </pre>
</details>

## Trail (koseihelper.trail)

Creates a trail similar to the player's trail when dashing. Useful for decals that move (e.g. koseihelper.moving, staticMover, entity movers, etc).

**Variables:**

* `duration` - How long it takes for each trail image to completely disappear, in seconds. **Default value**: 0.5.
* `spawnInterval` - How long between each trail image. Values that are too low might impact performance. It is recommended to consider moving speed while customizing this value. **Default value**: 0.1.
* `color` - If the trail should be tinted with a specific color. Supports alphas. **Default value**: ffffff66 (white at 40% transparency).

<details>
  <summary>Examples</summary>
  <pre>

  <koseihelper.trail color="f94a4a"/>
  <koseihelper.trail duration="0.75" spawnInterval="0.15" color="ffffff22"/>
  </pre>
</details>
