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

## Multi Flag Swap (koseihelper.multiflagSwap)

Allows swapping the texture of a decal depending on multiple different flags.

**Variables:**

* `flagN` - The name of the flag (where N is a number) that will determine the `pathN` with the matching N, starting from 1. If multiple flags are enabled at the same time, the lowest numbers will take precedence (e.g. if flag2 and flag4 are enabled, the decal will use the texture of path2).
* `pathN` - The path of the texture, relative to `decals/`. There should be a path specified for each flag.

<details>
  <summary>Examples</summary>
  <pre><code>&lt;decal path="KoseiDiamond/myMap/someDefaultTexture"&gt;
  &lt;koseihelper.multiflagSwap
    flag1="highestPriorityFlag" path1="KoseiDiamond/myMap/oneDecal"
    flag2="mediumPriorityFlag" path2="KoseiDiamond/myMap/anotherDecal"
    flag3="lowestPriorityFlag" path3="KoseiDiamond/myMap/yetAnotherDecal" /&gt;
&lt;/decal&gt;</code></pre>
</details>

## Counter Swap (koseihelper.counterSwap)

Allows swapping the texture of a decal depending on the value of a session counter.

**Variables:**

* `counter` - The name of the session counter.
* `valueForPathN` - If the counter has exactly the value specified, the texture will swap to the `pathN` where N matches the number.
* `pathN` - The path of the texture, relative to `decals/`, when the counter has exactly the value specified in `valueForPathN`. Note that these paths take precedence over greater/lesser "fallback" paths.
* `greaterThan` - If the counter is not matching a specific value in other `valueForPathN` tags, and it's greater than the specified value, it will swap the texture to the path `pathGreaterThan`.
* `pathGreaterThan` - The path of the texture, relative to `decals/`, when the counter is greater than the value specified in `greaterThan`.
* `lessThan` - If the counter is not matching a specific value in other `valueForPathN` tags, and it's lesser than the specified value, it will swap the texture to the path `pathLessThan`.
* `pathLessThan` - The path of the texture, relative to `decals/`, when the counter is less than the value specified in `lessThan`.

<details>
  <summary>Examples</summary>
  <pre><code>&lt;decal path="KoseiDiamond/myMap/someDefaultTexture"&gt;
  &lt;koseihelper.counter
    counter="counterForDecal"
    valueForPath1="2" path1="KoseiDiamond/myMap/something"
    valueForPath2="4" path2="KoseiDiamond/myMap/anotherThing"
    valueForPath3="8" path3="KoseiDiamond/myMap/yetAnotherThing"
    greaterThan="15" pathGreaterThan="KoseiDiamond/myMap/fallbackIfGreater"
    lessThan="0" pathLessThan="KoseiDiamond/myMap/fallbackIfNegative" /&gt;
&lt;/decal&gt;</code></pre>
</details>
