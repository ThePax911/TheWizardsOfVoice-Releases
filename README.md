# The Wizards of Voice

**[Download the Windows launcher](https://github.com/ThePax911/TheWizardsOfVoice-Releases/releases/latest/download/WizardsLauncher.exe)**

Choose a wizard, equip four spells and fight in The Ossuary or Ember Keep. Play against Aster in a practice duel or host a match for up to six people. The first wizard with five eliminations wins.

## Install and update

1. Save **WizardsLauncher.exe** somewhere you can find it again.
2. Open it to download the game, then select **Play**. No GitHub account or sign-in is needed.
3. Open the same launcher each time you play. It checks for updates and installs new game versions automatically. If the check fails, you can launch your existing installation offline.

If you used the original private launcher, download this one once. It will find your existing installation and settings.

**[Standalone Windows ZIP](https://github.com/ThePax911/TheWizardsOfVoice-Releases/releases/latest/download/TheWizardsOfVoice-win64.zip)** is also available. Extract all five files into the same folder and run **The Wizards of Voice.exe**. Standalone players need to download new versions manually.

Use a 64-bit Windows PC with .NET Framework 4.8. Voice casting is optional.

## Choose a wizard

Select **Class** on the title screen. Arcanist equips Ember, Frost Lance, Ward and Blink. Pyromancer equips Ember, Volley, Nova and Mend. Tempest equips Frost Lance, Storm, Mend and Blink. In **Custom**, press the arrow beside a slot to choose from 12 spells. Picking an equipped spell swaps the slots. Choose an outfit and press **Equip spellbook**. Your choices are saved on this computer.

The host can switch between The Ossuary and Ember Keep with the Map button. Select Practice duel to fight Aster. For PvP choose Host arena and give the other players your reachable IP address. They choose Join arena and enter it. On a LAN, allow the game through the Windows firewall for your private network if prompted. The game uses UDP 28777. There is no public matchmaking, relay or automatic router setup. Use the same game version on all PCs.

## Controls

| Action | Input |
| --- | --- |
| Move and jump | WASD and Space |
| Walk more quietly | Hold Shift while moving |
| Aim | Mouse |
| Cast slots 1–4 | Left click, right click, Q, E or number keys 1–4 |
| Toggle microphone | M or the microphone button |
| Show scores | Hold Tab |
| Menu, voice timing and mouse sensitivity | Escape |
| Fullscreen | F11 |

The mic starts off. Enable it at the title screen and say a spell to see the recognition result without casting. In a duel, saying an equipped name immediately casts it along the crosshair or on the caster. The HUD shows the four names and cooldowns. Menus pause solo practice. Network matches continue.

The listener focuses on your four equipped spells. **Fast** can cast from an early recognition result. If you notice unintended casts, press Escape and select **Voice timing** to switch to **Confirmed**. Short alternatives for Ward and Storm are listed below.

| Say | Effect |
| --- | --- |
| Ember | Explosive fireball with 34 direct damage |
| Frost Lance | Instant ray with 38 damage and a slow |
| Ward, Shield, Guard or Barrier | Block all damage for 2.25 seconds |
| Blink | Move up to 5.35 metres forward, stopping at walls |
| Volley | Fire five bolts dealing 15 damage each |
| Mend | Restore up to 32 health |
| Storm, Lightning or Thunder | Deal 31 damage and arc for 22 to a nearby enemy |
| Nova | Deal 42 damage within five metres and line of sight |
| Siphon or Drain | Steal up to 24 health from a target within 18 metres |
| Gust or Wind Blast | Push rivals back and deal 18 damage in a seven-metre cone |
| Haste or Speed | Clear frost and move 55% faster for four seconds |
| Meteor | Mark a spot within 18 metres. After 0.9 seconds, deal 58 damage in a 3.75-metre radius |

Listener.exe uses the local Windows desktop English speech recognizer and default recording device. It sends spell IDs and status messages over loopback. The game does not record sound to disk or send voice audio to the host. If the mic fails, check Windows microphone permissions for desktop apps, the default input device and an installed English speech pack. Keyboard and mouse casting work with voice disabled.

## Credits

The game features sounds by [TomMusic](https://tommusic.itch.io/free-fantasy-200-sfx-pack) and effects adapted from [gennai's Godot 4 Free VFX](https://github.com/kai777123/godot-4-free-vfx), the [Godot VFX Library](https://github.com/iHoshiii/Godot-VFX) and [GonchoMaster's Frozen shader](https://godotshaders.com/shader/hyper-status-frozen-ice-crust-that-creeps-up-any-mesh/). See Engine notices.txt for licenses.
