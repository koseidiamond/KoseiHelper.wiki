# Table of contents
* [Entities](#entities)
  * [Miscellaneous](#miscellaneous)
  * [Blocks](#blocks)
  * [Refills](#refills)
  * [Controllers](#controllers)
* [Triggers](#triggers)
* [Crossover Collab](#crossover-collab)
* [Magic Ink](#magic-ink)
* [Obsolete](#obsolete)

# Entities

All entities that don't provide direct sprite/texture fields are customizable through Sprites.xml. Feel free to change the animations as you need. You can copy the sprite tags and paste them into your own Sprites.xml. Make sure your path is unique.

## Miscellaneous

### Entity Resizer
It can resize the entities specified. Works better with entities that use sprites/images, and does not work with tileset-based entities. Some entities have colliders that are not properly resized either, but at least the vanilla entities from the default list should work. It can be assigned to a session counter/slider or resize the entity under certain settings. Very customizable.
### Entity Tinter
It can recolor any (most) entities specified. Works with entities that use sprites, images or tilesets, but not entities that are partially or totally drawn with code (like dream blocks, particles, outlines and such). It can be assigned to a session counter/slider or tint the entity under certain settings. Highly customizable.
### Shape Renderer
Allows you to display a custom shape/text/image, optionally only on debug (Install CelesteTAS to be able to see debug/hitboxes). Shapes range from lines, rectangles, ellipses, etc. They can be pixelated or in HQ.
### Custom Bird Tutorial
Another customizable bird tutorial, but this one allows high customization of the UI bubble/box, including its colors. Note that these birds use flags instead of Bird Tutorial Triggers.
### Conveyor
VVVVVV-inspired conveyors that are 1 tile high and work similarly to Factory Helper conveyors, but for any specified entities and new attributes (custom speed, custom texture/sfx, flags to toggle the direction). They should be compatible with upside down gravity.
### Light Reactive Blocks
Blocks that become visible and collidable depending on the darkness (light) level. They also ensure that the player can't get stuck inside, like Exit Blocks.
You can try Light Triggers or combine with other darkness mechanics, like GameHelper's Flashlight.
### Flag Fake Berry
Similar to Troll Berries, these can set a flag upon "collection" and can reappear instantly or on room reload.
### Special Flutterbird
Highly customizable flutterbirds that can spawn other flutterbirds or be used as gameplay elements (they can shoot, chase and kill you, bounce you, give coyote frames or explode). Unlike vanilla flutterbirds, these are Actors, which means they have actual physics and can be squished. They can also set a flag when flying away.
### Custom Cobweb
Draws multiple lines like cobwebs. Supports colors, depth, thickness, wobbliness customization options and is not automatically deleted when it's not attached to a solid.
### Reskinnable Parallax Debris
The Foreground Debris from vanilla but as a more general and customizable image that can move in sines or rotate over itself.
### Goomba
This entity can follow the player horizontally or move in a fixed direction. Kills on contact, and can optionally be bounced on. It has several customizable options, including spawning mini versions each x seconds, flying away like strawberries, or be winged. They can also interact with springs. Reskinnable. Can set a flag when killed.
### Plant
This entity can move in a cycle, move when the player gets near, or jump when the player is above, and works in all 4 directions. Optionally, it can also shoot. The bullets can melt Defrostable Blocks.
The small plants (Black and Jumping) respond like normal Actors (which means they can be pushed by blocks or fall down).
### Custom Wire
Lines that can have different colors, thickness, wobbliness and optionally move with wind. Can be made visible/invisible with a flag.
### Custom Hahaha
A group of sprites that wave towards a direction while playing a sound when a flag is true.
### Mary
Single-use flowers that launch the player with more or less strength depending on the mode. Compatible with Theo. They can also bubble the player back, slow time, or make the player bald.
### Custom Seeker Statue
Statues that can spawn a seeker when a condition is met (player distance or flags), with a few other custom options.
### Custom Trapdoor
Decorative entity. Vertical door that can be reskinned through Sprites.xml, change the sounds, or choose if the light can pass through it.
### Winged Key
They function as normal keys but they can fly away like winged strawberries at a customizable speed.
### Falling Platform/Donut
Jumpthroughs (platforms) that fall/move in the chosen direction at a custom speed, after a certain time standing on them. Two different visual variants of the same entity.
### Balls
**Puffer balls** and **Spring balls** are a combination of Snowballs and Puffers/Springs. They are customizable, supporting all 4 directions, sine variations, flags, offsets, and multiple of them per screen.
Additionally, spring balls have some visual options and can track Theo instead.
*Note: Unlike controller entities, the position of these entities (or, well, "semi-controllers") determines where they will first appear on the chosen axis.*
### Custom Player Seeker
The Player Seeker, but more functional. Includes multiple customization options and a new game mode where you can swap between Madeline and the Seeker with a custom button press. It has multiple new interactions with vanilla entities, including:
- **Touch Switches** (they are enabled).
- Most **dangerous entities** kill the seeker on contact (spikes kill regardless of the direction).
- **Seekers** can be attacked by the Player Seeker.
- Being inside **water** disallows dashes.
- **Flag triggers** can be enabled.
- **Puffers**, **boosters** and **feathers** will disappear. On consumption, puffers explode, boosters light up the room a bit, and feathers give a slight speed bonus.
- **Bumpers** behave as usual, but normal ones will push Madeline too!
- **Core Mode** can be toggled with switches as normal.
- Entities that react to player dashes, like **Swap blocks**, will react as normal.
- **Dream blocks** break when dashed twice.
- **Dash blocks** can be broken as normal. Same for **Temple Cracked Blocks** and **Bounce Blocks**.
- **Kevins** can be enabled with a dash.
- If the **Switch Characters** mode is enabled, the Player Seeker **can be bounced** when controlling Madeline.
- If the Player Seeker gets stuck inside a **Seeker Barrier**, it will be **crushed**.
- They are also vulnerable to Left/Right **Wind**.
- The flag `kosei_PlayerSeeker` will be true while controlling the Player Seeker.

## Blocks

### Bricks
Blocks of fixed size that can be broken from below (while not crouched or in a feather).
They have an ice variant (with the Defrostable Block functionality combined) and a fortress variant (only breakable with red boosters/badeline launches or setting the flag `KoseiHelper_BreakFortressBrick`).
Goombas on top will be killed if the block is hit (regardless of whether it is destroyed) and Theos on top will be bumped.
Bricks can also optionally break when they are hit by a Crush block (Kevin block).
### Defrostable Block
Ice blocks that melt when they come in contact with a bullet or if the Core Mode is hot.
### Oshiro Doors
Oshiro/ghost doors that are slightly bouncy but have more options (mainly visual/sfx and the option to always refill a dash, being one use, or bounce slightly differently). They come in two flavors: sprite or tileset (resizable).
### Custom Temple Cracked Block
The red blocks in chapter 5 that can be broken by seekers, but allowing custom visuals (debris, texture and tint), sounds, and health (requiring x number of hits to be destroyed).
### Shatter Block
Ported from Strawberry Jam (Fractured Iridescence), with some new extra options. These blocks can be destroyed if the player has enough speed.
### Custom Golden Block
A customizable block that appears if the player enters the room while carrying a golden berry (or any berry, or a key, or even a flag).

## Refills

### Tile Refill
Can enable or disable the Collidable and Visible properties of foreground tiles.
### Bound Refill
Outbound refills allow the player to escape the current screen. Inbound refills bound the player to the screen they are overlapping.
### Puffer Refill
A refill that grants a puffer explosion after the player dashes.
### Flag/Counter Refills
Refill that sets a flag to true until the player dashes again or dies.
Refill that increases or decreases the counter `KoseiHelper_CounterRefill` when collected or when dashing after collecting it.

# Controllers

### FCS (Flag Counter Slider) Translator
Global manager that automatically translates one variable into another, with options to reverse values or multiply them by a factor. It can also transform a series of flags into a single counter/slider (or a counter/slider into a flag + its value) by using a suffix.

### Talk Component Customizator
Allows full customization of talk components (interaction icons). The icons can be tinted, stretched, animated or even replaced by text. It can affect the closest entity with a talk component or all talk components in the room.

### Set Flag Prefix On Spawn Controller
Sets or unsets all flags that start with a given prefix when the room is reloaded. 

### Game Data Controller
Automatically detects the following game variables and updates them as a flag (boolean), counter (integer) or slider (float):
- Bloom level and Darkness level
- Carrying a golden, or started the map from a golden death
- Dash attack, demo dashing
- Ducking, on ground, on safe ground, facing direction
- Number of deaths, if just respawned
- Transitioning between rooms
- Wall slide timer, Feather timer, glider boost timer
- Horizontal wind level
- Player state and stamina
- Currently being launched (puffer)
- Times jumped/dashed
- Speed (X/Y), forceMoveX
- World Position (X/Y)
- Anxiety and TimeRate levels

### Set Flag On Berry Collection Controller
This controller sets a flag to the specified state when a berry of a certain type, or any type (golden/silver/red/winged/ghost/moon) is collected.
Additionally, it keeps track of the amount of berries collected in the current map.

### Evil Holdable Controller
Any holdables in the room will kill you after being holded for a certain time, or drain your stamina/dash, or optionally be auto-dropped if you run out of stamina.
### Kill Theo On Touch Controller
Kills Theo when he touches solids or specified entities. You can also place Safe Theo Areas to have a safe place where Theo will not be killed.
### Spawn To Flag Controller
Sets a flag with the current coordinates when the room is loaded and unsets all other flags that share the same prefix.
Useful to make things like having entities behave differently when a spawn point is changed in a multi-spawn room, and having them change only when the room is loaded (through transition or respawning) instead of changing during gameplay.
### Debug Map Controller
Allows you to customize the Debug Map. It has color options for most things, the ability to hide keys/berries/spawns, remove the red blink, or prevent the players from using it based on a flag.
### Dash Limiter Controller
Controller that limits the amount of dashes/demodashes that you can do per room. If you run out of dashes, you die. It can display the dashes left with indicators.
### Counter/Slider Bar Controller
Displays a customizable UI bar that shows the value of a counter/slider (integer/float) between 0 and a max value. This bar can render with the chosen color or with a custom image.
### Flag/Counter Refill Controller
Allows customization of the flags/counters and hair color that Flag/Counter Refills give.
### IRL Controller
Sets flags depending on the time of the day, day and month. For example, if it's 17:01, November 18th, the flags `kosei_irlMinute01`, `kosei_irlHour17`, `kosei_irlDay18` and `kosei_irlMonth11` will be set. It also sets the flags `kosei_irlMorning`, `kosei_irlAfternoon` and `kosei_irlNight`.
It also has an option to adapt the darkness of the room to the current hour. It also sets a flag with the SaveData name of the player and check if they have a GamePad connected. You can see the flags with Mapping Utils.
### Custom Pause Controller
Allows customization of the Pause Menu, disabling Retry, Save&Quit, disable pausing, killing player after pausing, or preventing the timer from running on rooms with the controller.
### Autoscroller Controller
This controller moves the camera in the specified direction as soon as the player starts moving. The player can be killed or pushed (safely or not) if they get behind the camera.
If the speed is changed, the parts of the screen where the player is forced to stay can have an offset due to the camera movement, so it's recommended to adjust the offsets or the Camera Catchup Speed.
Multiple autoscrollers on the same room, inverted gravity or zoom out are not supported.
### Sleepy Controller
A silly controller that makes the player to take short naps every certain intervals of time (random or fixed). While sleeping, the player will keep travelling in the same direction/speed they were moving before the nap.
### Entity Spawners / Spawn Controller
The **Entity Spawner Controllers** allow you to spawn different types of entities on a certain position when a condition is met. They are highly customizable.
- You can specify the position where the entity will spawn. This position can be relative to the player (always left/right), adjusting to the facing or not (in front of/behind), or always in a fixed position. Noded entities (like swap blocks) also support these settings for the node (nodes can be disabled for custom entities).
- The following **entities** have preset options: Puffers, Clouds, Badeline orbs, Fake hearts, Dream blocks, Boosters, Bumpers, Ice/Lava barriers, Dash blocks, Core blocks, Falling blocks, Feathers, Ice/Fireballs, Moving blocks, Refills, Seekers, Swap blocks, Zip movers, Crumble platforms, Glass blocks, Starjump blocks, Jump throughs, Floaty blocks, Kevins, Water, Spinners, Springs, Berries and Decals. Player Spawns are supported, even if they're not an entity.
You can also "spawn" (set to true) new flags that follow the naming `koseiFlagN` where `N` is a number that increases each time it's "spawned" (koseiFlag9, koseiFlag10, and so on), starting at `koseiFlag1`. Same for Counters, which go by the name `koseiCounterN`.
Advanced tip: You can use a Flag/Counter Spawner with a reasonable cycle as a main controller for cycling between multiple spawners.
- You can specify a **flag** that needs a specific value (true/false) before the Spawner has effect.
- You can specify a max number of entities that can spawn per room (**Limit**), the time that needs to pass until a new one can appear (**Cooldown**) and if they should disappear after a certain time (TTL or **Time To Live**).
- Appear/disappear **sounds** are customizable. Set them to `event:/none` if you don't want a sound.
- The following **spawn conditions/modes** are supported: **OnFlagEnabled** (when a spawn flag toggles its value), **OnDash** (whenever the player dashes, or every certain amount of dashes), **OnCassetteBeat** (when the beat of the cassette changes), **OnCustomButtonPress** (this button can be configured in Mod Settings), **OnSpeedX** (whenever the player reaches a certain speed threshold), **OnJump** and **OnInterval** (every x seconds).
- Entities with **sizes** can be adjusted as needed (blocks, jumpthrus and crumble platforms).
- Optionally, spawning an entity can **spend** one **dash or** all of your **stamina**.
- Each entity has its own **settings**, similar to vanilla. Since they were adjusted manually, a few of them may have slight differences (Badeline orbs are single use and will always fly upwards. Dash blocks don't give the usual 3 freeze frames. Boosters and swap blocks don't render their usual outlines/bg respectively).
- You can combine multiple spawners with different settings each in the same room.
- For Custom/Modded Entities: Only the ones with EntityData are supported. You can specify key-value pairs but if you leave some empty, the default values will be used instead (for example, not specifying a `winged`, `false` attribute for a `Celeste.Strawberry` will fall to the default value, `false`). You can use ILSpy or Mapping Utils to see the code (more specifically the constructor) of an entity, but when in doubt, you can try to input the names that you see on the Lönn plugin.
- Additionally, they update session sliders (aka floats), one for the cooldown of each Spawner, and another one for the last entity spawned of a certain type. It is recommended to use Mapping Utils to check their names if you need to use these.
- They also come with a **Mouse Mode**, which appears after setting the Spawn Condition to Left/Right click, and allows you to spawn a specific entity (or any entities from a customizable list) at the mouse position. Optionally, entities can also be dragged around the screen.
- It is also possible to spawn entities at random inside a specific area, and customize the randomness. In this mode, entities can have a tendency to group (cluster) or scatter, or maintain a minimum distance between each other (recommended) with a Grid Size. It is also possible to determine whether the chosen spots should be eligible as a valid spawn spot again or not.
### Entity Spawn Areas
Useful for the feature mentioned above: Any entity spawners that match the same color of a specific area (or group of areas) will spawn entities inside it. These areas have a collider, so they are compatible with entity movers and such. Get creative!
### Climbjump Controller
Modifies the climbjump and wallboosting mechanics so they are more customizable, including stamina management, visuals, speed, and leniency.

# Triggers

### Swap Tileset Trigger
Allows converting one fg/bg tileset type into a different one. It can also play a flash effect and a sound.
It affects the entire room, even after death. Tilesets will go back to normal after reloading the map (Save and Quit, F5...).
### Create Spawn Point Trigger
Creates a new spawn point and immediately sets it. This spawn is created at the player position when the trigger was activated (e.g. when entering it). These special spawn points don't appear on debug map, but are saved even after reloading the map/game.
### Force Throw Trigger
It forces the player to immediately throw the holdable, even before the grabbing animation finishes. Supports flags and different trigger modes.
### Force Hiccup Trigger
It forces the player to have a **hiccup** (like a minijump) when they enter/exit the trigger, stay inside (on a certain interval) or when the cassette beat changes. Supports flags.
### OOB Trigger
The trigger variant of Bounded Refills. Allows the player to explore the physical space of others without transitioning, or be bounded (transition) to a certain screen.
### Kill If Not Grounded Trigger
If the player enters the trigger and they are not on the ground (or optionally, climbing), they will die. Also works in the opposite case (only while grounded).
### Metadata Trigger
Allows to change the Map/Room metadata. Most changes only have effect once the room reloads (read the tooltips).
### Detach Follower Trigger
Detaches entities that follow the player like strawberries, keys, etc.
### Replace Entities Trigger
Allows replacing all entities of one type into a different type. Contains a full list of vanilla entities as presets, but be careful with it. Supports flags and different trigger modes. This trigger can have nodes, representing the nodes of the new entity that will appear. The notes represent the relative distance towards their start position. For example, if the trigger is 16x16 pixels, and the node is exactly on the middle of the right side, it is equivalent to have the node 1 tile away from your entity, since the node is 1 tile to the right of the center of this trigger.
### Replace Speed With Stored Speed Trigger
The first time the player enters the trigger, the speed will be stored. When entering again, the current speed will be replaced by the previously stored speed. Has an option to permanently store the first speed or updating every time it is entered, storing the direction or not, or adding both speeds instead of replacing it.
There is also a separate trigger for only Storing Speed, which can then be used with this trigger.
### Restart Game Trigger
This trigger can fully restart the game (please don't) or the current level. Be careful with this if you want to make serious gameplay, ensuring that it can't restart the level once per frame.
### Reverse Depths Trigger
It can reverse the depth of all entities including decals (e.g. a spinner would be 8500 instead of -8500), tiles (like White Blocks) or stylegrounds (their order).
### Selfie Trigger
Displays an image. Pretty similar to Memos but relative to portraits and goes away with one button press. Can be interacted.
### Set Window Size Trigger
It can fade from a direction and adjust the size of the game screen accordingly, or set it to fullscreen.
### Slider Fade Trigger
Allows fading the value of a slider (float) from a value A to a value B depending on the position of the player.
### Styleground Modifier Trigger
Allows modification of a specific field of a parallax styleground (or group of stylegrounds) or link the value of the field to a Flag/Counter/Slider.
Pair it with the Game Data Controller to make stylegrounds to be more transparent depending on your speed, be slowly tinted into a certain color, follow the player, face the same direction as you, etc.

# Crossover Collab

These are entities and triggers ported from Crossover Collab. They might have slightly different behavior or extra features that the original ones didn't.

### Chest
Interactable entity that gives a semi-random amount of coins (increasing a counter) and displays a message. It can require a flag to be opened and offers the option to give x2 the reward if another flag is set.

### Ladder
Climbable entity. You can customize the sprite and colors or you can make it invisible and place it on top of bg tiles/decals. The mechanic is very customizable and there's a lot of associated tech and movements that you can do with it.

### Map Controller
Place one in a global room. Allows opening an HD image with a custom button press, and optionally show the player's location (if the flag `map_WaywardCompass` is set, or how many berries are in the current room (if the flag `map_CollectorsMap` is set). Supports progressively unlocking multiple stacked layers (unlocking each with the flags `map_LayerName`).

### Compass Controller
Displays the player location on the Map. You can place multiple Compasses per-room to be more precise with this location (the Compass closest to the player will be picked when the Map is opened).

### Flute Controller
Toggles the dreaming state (Enable/Disable Dream Blocks) aand optionally the first and second music layers too.

### Return To Room Controller
Allows going back to the specified room from the Pause Menu. You can choose where this option is named and located on the menu, if berries will be lost or if it should play a sound.

### Water Droplet Spawner
Spawns a pixel of liquid that falls down at a specified speed. You can choose how long between each spawn, the sounds they make, depth, color, etc. Droplets can also be magical (rainbow) and give +1 ink.

### Custom Bubble
Shields from feathers but without the feather. They can be completely reskinned or tinted, along with other visual options. They can also optionally give freeze frames or coyote frames, be broken with a dash or touching them, restore dash/stamina or not, release from red boosters, or multiply your speed. Bubbles can also be magical (rainbow) and give +50 ink when popped.

### Shadow Cloak
Permanent shadow dashing (invincible dashing) with a custom cooldown. Can optionally require a flag to work.

### Balloon Trip Collectable
Respritable collectables that increase (or multiply) a counter and play a sound. The hitbox is customizable too.

### Move Block Crystal
Refills that can break vanilla Move Blocks, redirect them, or activate them.
*Note: Not compatible with Communal Helper's Connected Move Blocks.

### Prevent Duck Trigger
Disallows crouching.

### Force Facing Direction
Forces the player to always look in the direction they are travelling.
*Tip: Useful for Aurora Helper's Geometry Dash crystals.

# Magic Ink

Mechanic that allows painting magical ink on-screen with your mouse. Several entities can also spawn ink. This mechanic is enabled by placing the controller. Magical Ink is CelesteNet-compatible.

### Magical Ink Controller
With a Magical Ink Controller active, you can draw on-screen with your mouse and place solid rainbow paintstrokes. These paintstrokes can be destroyed with the Nemesis Gun, Oshiro or Badeline Boss attacks, or disappear with time. You can also customize how thick the paintstrokes should be and whether the player should die if they run out of ink (useful as a health system).

The amount of available ink will be displayed in the top-left corner or above the player (customizable under Mod Options > Kosei Helper). Ink can be recovered through several means: natural regeneration, Magical Ink Collectables, shattering paintstrokes (e.g. with the Gun), with a Magical Ink Trigger, shattering Custom Bubbles, or getting magical droplets.
Being too close to a Dark Mary will also drain your ink.

### Magic Ink Collectable

Collectables restore ink and they are optionally capable of overflowing the ink bar once. They come with two presets, one for each use case.

### Magic Booster

They work functionally the same as a Red Booster, but leaving a magic trail behind.

### Magic Ink Box

These boxes can be pushed away with a dash and leave a magic trail behind. Optionally, they have a health system (shown with a glyph) and will break after they take enough hits.

### Magic Prevention Area

They disallow you to paint inside them. This includes magical entities. These areas can optionally drain your ink while you're inside.

### Magic Ink Trigger

These triggers can add or substract a certain amount on ink when you enter/exit or while you're inside. They are flag-compatible.

# Obsolete

These entities/triggers have been deprecated and their plugins are unavailable. You can copy them from the LoennPrivate folder into your Loenn folder if you really want to use them.

### Trigger Spinner
"Spinners" that appear only after the player touches them and leaves the hitbox.
They have the vanilla colors and can be attached to solids.
*Note: FrostHelper spinners have a similar feature.

### Debug Map Controller
This controller allows general customization of the debug map, like the grid lines or parts of rooms (like player spawns). Only one set of rooms can be specified, and only one of these controllers can be placed per map.
It is required to place one of these to render Debug Map Shapes (you can specify an invalid room name if you only want that feature).
Note that this entity must be loaded, so you should probably place it in the intro room or a global room.
Warning: Not compatible with GameHelper debug entities. It is recommended to use those instead, unless you need a very specific feature.

### Debug Map Shape
Displays customizable shapes (circles, rectangles, images or text).
Supports animated images and HD images, etc.
Warning: Not compatible with GameHelper debug entities. It is recommended to use those instead, unless you need a very specific feature.