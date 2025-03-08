The Nemesis gun is a heavily modified version of Guneline **(coming soon!)**. Gives the player a weapon that can interact with most vanilla entities (+ a few others) and, optionally, have some effects on the player (like consuming a dash or producing a backboost).
This gun can be enabled by setting the flag `EnableNemesisGun`. It can be customized through two triggers, Nemesis Gun Settings and Nemesis Gun Interactions.
Additionally, the flag `KoseiHelper_playerIsShooting` will be true while there is a bullet on the screen.
You can make your own custom weapons, and with some external tools, even swap them out.

# Settings

The following features are available:

- The **visuals** can be customized, including the texture of the gun, particles, bullets, and also the **sounds**.
- The player can experience **recoil** (or "backboost") when shooting, with a customizable cooldown to prevent infinite speed building. Set it to 0 if you don't want recoil.
- By default, the player can shoot in 4 **directions**. You can choose whether diagonal shooting should be allowed too, or restrict it to only left/right.
- The bullets have a customizable **lifetime** and **speed**. Both of them determine the maximum distance achieved before disappearing.
- Using the gun can consume a **dash**, entirely replace the dash ability (regardless of inventory/variants), or synergize with dashes. A **custom keybind** is available under Mod Options > Kosei Helper.

# Interactions

The following interactions are supported. These interactions can be customized or toggled off:

- The player can die when shooting themselves or when shooting at their own golden/silver berry.
- Theo can be killed, be bounced or do a tiny jump.
- Badeline orbs can attract the player when shot.
- Enemies (Badeline bosses, Oshiro, [goombas](#goomba), seekers, and [plants](#plant)) can be killed/stunned.
- Shields from feathers, [Mary](#mary), Dash blocks, Core blocks and [Custom Temple Cracked Blocks](#custom-temple-cracked-block) or Temple Cracked Bocks can be destroyed.
- Spinners can shatter (FrostHelper spinners are supported). Dust bunnies and blades/stars can be affected too.
- Hearts/Summit gems can be collected.
- Bumpers and springs can bounce back the bullets.
- Collectables (keys, berries, gems, hearts) can be obtained.
- Refills can be consumed.
- Puffers can explode or be bounced.
- [Defrostable blocks](#defrostable-block) melt.
- Falling blocks and [Falling platforms](#falling-platform/donut) can start falling.
- Bullets can go through active dream blocks.
- Kevins can be hit like with a dash.
- Dash switches can be pressed.
- Bullets have a certain friction on water.
- Touch switches (and Helping Hand's flag touch switches) can be turned on.
- Birds go away when shot.
- Certain deco entities, like flutterbirds or doors, can react too.