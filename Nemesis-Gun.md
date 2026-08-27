The Nemesis gun is a heavily modified version of Guneline. Gives the player a weapon that can interact with most vanilla entities (+ a few others) and, optionally, have some effects on the player (like consuming a dash or producing a backboost).
This gun can be enabled by setting the flag `EnableNemesisGun`. It can be customized through two triggers, Nemesis Gun Settings and Nemesis Gun Interactions.

Additionally, the flag `KoseiHelper_playerIsShooting` will be true while there is a bullet on the screen.
You can make your own custom weapons, and with some external tools (like setting a flag on button press), even swap them out.

**Important:** While players can have their own settings and play with the gun in any vanilla or modded maps, some individual maps can override the settings/interactions with their own triggers. If you're a mapper, you probably want to use both triggers, unless you don't mind players customizing their gun in your map.
Settings can also be reset to the default ones from the Overworld menu.

_Fun fact! You can shoot any entities by combining the gun with an [Entity Spawner](#entity-spawners) and an Attach Container from Eevee Helper (example in the [Weapon picker](#weapon-picker) below)._

The Nemesis Gun is CelesteNet-compatible. Players can shoot you and kill you if you have the option enabled _(Mod Options > Kosei Helper > Gun Interactions > Can Kill Player)_.

# Settings

The following features are available:

- The **visuals** can be customized, including the texture of the gun, particles (custom or from a preset), bullets, and also the **sounds**.
- The player can experience **recoil** (or "backboost") when shooting, with a customizable cooldown to prevent infinite speed building. Set it to 0 if you don't want recoil.
- By default, the player can shoot in 4 **directions**. You can choose whether diagonal shooting should be allowed too, or restrict it to only left/right.
- The bullets have a customizable **lifetime** and **speed**. Both of them determine the maximum distance achieved before disappearing.
- Using the gun can consume a **dash**, entirely replace the dash ability (regardless of inventory/variants), or synergize with dashes. A **custom keybind** is available under Mod Options > Kosei Helper.
- It is possible to hold a button (gun machine mode) or shoot once per button press.

# Interactions

The following interactions are supported. These interactions can be customized or toggled off:

- The player can die when shooting themselves or when shooting at their own golden/silver berry.
- Theo can be killed, be bounced or do a tiny jump.
- Jellyfishes can be killed, bounced or "thrown". If they are floating ("bubble") they will stop doing so.
- Badeline orbs can attract the player when shot.
- Enemies (Badeline bosses, Oshiro, [goombas](#goomba), seekers, and [plants](#plant)) can be killed/stunned.
- Shields from feathers, [Mary](#mary), Dash blocks, Core blocks and [Custom Temple Cracked Blocks](#custom-temple-cracked-block) or Temple Cracked Bocks can be destroyed.
- Fragile clouds are destroyed.
- Spinners can shatter (FrostHelper spinners are supported). Dust bunnies and blades/stars can be affected too.
- Bumpers and springs can bounce back the bullets.
- Collectables (keys, berries, gems, hearts) can be obtained.
- Refills and feathers can be consumed.
- Puffers can explode or be bounced.
- Core mode toggles can be toggled.
- [Defrostable blocks](#defrostable-block) melt.
- Falling blocks and [Falling platforms](#falling-platform/donut) can start falling.
- Bullets can go through active dream blocks or shatter them.
- Swap blocks can be individually moved. (Compatible with FrostHelper's Toggle Swap Blocks)
- Dash switches can be pressed.
- Bullets have a certain friction on water.
- Touch switches (and Helping Hand's flag touch switches) can be turned on.
- Birds go away when shot.
- Moving Blocks can be activated if they are not moving already.
- Kevins can be activated in the corresponding direction.
- Certain deco entities (like doors) can react too.
- Optionally, bullets can collide with platform entities (like clouds) or sideways/upside down jumpthroughs from Helping Hand.

# Weapon picker

Is the menu too overwhelming, or are you having trouble finding a weapon that feels good to use? Use the [Weapon Picker](https://koseidiamond.github.io/KoseiHelper/) to choose between several presets!

You can directly copy a trigger from that page, then Ctrl+V in Lönn to paste your preset!
(20/09/2025 notice: The picker is obsolete as it has old placements. It is a good reference, but new fields don't appear on these presets yet)