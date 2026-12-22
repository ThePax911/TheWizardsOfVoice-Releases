# The Wizards of Voice

**[Download the Windows launcher](https://github.com/ThePax911/TheWizardsOfVoice-Releases/releases/latest/download/WizardsLauncher.exe)**

Choose a wizard, equip four spells and select a map below the wizard on the title screen. Play solo or host a lobby for up to six people.

## Choose a mode

- **Hollowvault · Co-op dungeon** — Explore two branching wings from the blue circle. Hold **Tab** for the map, party positions and bosses. Stand inside the green rings beneath floating crystals to heal. Each wing holds a Warden. Defeat both to open the iron gate, then follow the central passage to the Pale Regent. Killing the lich clears the dungeon for everyone. Enemies have more health with a larger party. Choose **Explore solo** to play alone, or add companion bots to fight alongside you.
- **Crownfall · Nexus siege** — Players alternate between Azure and Ruby in lobby order, up to three per side. Protect your two spires and your central nexus. Take the outer lanes to destroy both enemy spires, then break the exposed nexus to win. The paired bars show west and east spire health. Once a side loses both spires, its bar shows nexus health. Skeleton guards advance in all three lanes. Every 18 seconds each team gets another wave, up to two guards per lane. They engage enemies and can damage exposed objectives.
- **The Ossuary and Ember Keep · Free for all** — Beat the practice bots to five eliminations or compete with friends to a score selected by the host.

**Replay a dungeon.** Select Hollowvault below your wizard. Leave **Random seed** empty for a new dungeon or type up to eight digits to repeat a layout. The host can also select **Reroll** in the lobby. Everyone shares the same seed, shown during play. Rematches keep that layout.

**Test with bots.** Click **Solo bots** to cycle from zero to five, then launch practice. Choose five in Crownfall for 3v3. In a hosted lobby use **Add bot** or **Remove bot** before starting. Each bot takes one of six seats. If the lobby is full, a friend who joins replaces a bot. Only humans need to ready up.

The arrow at the top guides you through Hollowvault’s corridors or points toward a Crownfall objective. Friendly fire is off in these modes. Defeated wizards respawn, and progress on objectives lasts until the end of the round.

## Break cover and throw rivals

**Try Gust in the Ossuary.** Line up a rival with a crate stack behind them. A hard collision can break the crate and the barrel on top. The throw adds no extra health damage. You can aim and cast while airborne. Ward and spawn protection block throws, and landing gives you a brief break from further launches.

**Use cover while it lasts.** Crates, barrels, bookcases, lecterns, chests, coffins and Crownfall’s low outer-lane barricades can break. Look for cracks after a hit. A single Fireball weakens a fresh stone barricade enough for a Volley bolt to finish the job. A solid obstacle can shield you from the blast that destroys it. Afterward, players, bots and spells can use the opening.

Fire spells leave cooling scorch marks. The marks and debris are harmless. Broken cover stays gone until the next round, including if you reconnect. Dungeon gates and siege objectives keep their usual rules.

## Install and update

1. Save **WizardsLauncher.exe** somewhere you can find it again.
2. Open it to download the game, then select **Play**. No GitHub account or sign-in is needed.
3. Open the same launcher each time you play. It checks for updates and installs new game versions automatically. If the check fails, you can launch your existing installation offline.

If you used the original private launcher, download this one once. It will find your existing installation and settings.

**[Standalone Windows ZIP](https://github.com/ThePax911/TheWizardsOfVoice-Releases/releases/latest/download/TheWizardsOfVoice-win64.zip)** is also available. Extract all five files into the same folder and run **The Wizards of Voice.exe**. Standalone players need to download new versions manually.

Use a 64-bit Windows PC with .NET Framework 4.8. Voice casting is optional.

## Choose a wizard

Select **Class** on the title screen. Arcanist equips Ember, Frost Lance, Ward and Blink. Pyromancer equips Fireball, Volley, Nova and Mend. Tempest equips Frost Lance, Storm, Mend and Blink. In **Custom**, press the arrow beside a slot to choose from 15 spells. Picking an equipped spell swaps the slots. Choose an outfit and press **Equip spellbook**. Your choices are saved on this computer.

## Create or join a lobby

Update everyone’s game from the launcher, choose your spellbooks, then pick the same connection type. Two to six wizards can play.

### Internet with a room code

1. The host chooses **Create lobby → Internet** and selects **Copy lobby code**. Share the eight characters privately with friends.
2. Guests choose **Join lobby → Internet**, paste the code and select **Connect**. Capitalization, the dash and spaces are optional.

No account, IP entry or router change is needed. Anyone with the code can try to join while the lobby is open. It expires when the host leaves. [Atyha](https://godotengine.org/asset-library/asset/5646) uses public signaling services to arrange a direct WebRTC connection. Peers can see each other’s network addresses. Play with trusted friends. If a network blocks direct connections or you want relayed play, use Steam.

### Steam with invites or a code

1. Sign in to Steam on each PC and keep the game open. Select **Create lobby → Steam** on the host and **Join lobby → Steam** on guests. First use downloads a verified 27 MB [GodotSteam add-on](https://codeberg.org/godotsteam/godotsteam/releases/tag/v4.24-gde) from Codeberg.
2. The host chooses **Invite friends** and clicks **Invite** beside an online friend. Guests accept the invite in Steam, then select **Connect** in the game. If the invitation does not arrive, use **Copy code** and paste the full **S-** code on the Steam join screen.
3. Keep Steam running. This friends-only test uses Steam’s relay and [Valve’s shared sample App ID 480](https://partner.steamgames.com/doc/sdk/api/example). Steam may display **Spacewar** until you exit the game. Launch The Wizards of Voice from its own launcher before accepting an invite.

### LAN with a direct address

For computers on the same network, select **LAN**. The host uses **Copy address**. If several addresses are shown, choose the one on the same network with **Next address**. Guests paste it and select **Connect**. LAN uses UDP 28777.

### Start a match

The host cycles through all four maps using **Map**. Free-for-all maps also offer 3, 5 or 10 eliminations. Guests select **Ready up**. Changing rules, bots or the seed clears guest readiness. Once all guests are ready, the host selects **Start match**.

The lobby closes to new arrivals during a match. The host can press Escape and select **Return everyone to lobby** to let more people join. After a win the host can choose a rematch or reopen the lobby.

### Lost a connection?

If your connection drops during a match, use **Reconnect** on the title screen in the same running game. The host holds your seat for 45 seconds after detecting the disconnect. Rejoining restores your health, score and spellbook. The host needs to keep that round running. A closed host, rematch or reopened lobby ends the reservation. You can join a reopened lobby with its regular code.

Hold **Tab** to see ping to the host. The number beside **Jitter** shows how much that delay varies. A connection warning means that recent updates from the host are missing.

## Open mic and voice casting

**V** toggles open mic in multiplayer. **M** toggles local spell recognition. Turn both on to cast spells and let friends hear you shouting them. Both start off. With open mic on, you share ordinary speech and any other sounds the microphone picks up. No button needs to be held.

- In the lobby, everyone can hear you. In a match, voices come from the wizard’s position and fade out by 36 metres. Eliminated wizards cannot speak or listen until they respawn.
- The game shows **Speaking** when sending sound. Open mic stays on in the in-game menu, pauses when the window loses focus and resets when you leave or disconnect. Check the indicator before talking.
- Under **Options → Voice & proximity chat**, adjust **Player voices** from 0 to 200%, mute individual players, or enable open mic and click **Measure room noise**. Stay quiet for two seconds. Speech transmission pauses while the game sets the noise gate. Lower the gate if words get cut off. Headphones help prevent feedback.
- Quiet speakers get an automatic boost. Arena sounds dip briefly while someone nearby is speaking. Start at 100% and raise **Player voices** if you need more.
- The host receives and routes game audio, including speech from players beyond the host’s listening range. Play with people you trust. The game keeps short audio buffers in memory and does not save recordings. Other participants can record what they hear.
- For a custom spell phrase, click the spell name to cycle through your four slots. Enter a unique phrase such as “crystal wall” for Ward, then click **Save phrase**. The original words still work. Clear the field and save to remove the extra phrase. These phrases stay on your PC.

## Combat feedback

Gold hit marks show damage dealt. A heavy hit makes the target flinch and adds a low thump. A glass chime and red KO mark an elimination. A cyan ripple and parry sound indicate a block. When you take damage, the amber part of your health bar shows how much you just lost. Curved indicators point toward the attacker. The feed at the top right shows the caster, spell icon and defeated wizard. **Shake** can be disabled independently, and **Low flash** also disables shake.

## Options

Open **Options** on the title screen, in the lobby or from the Escape menu. Adjust master volume, footstep volume, field of view and mouse sensitivity. Switch fullscreen, VSync, low flash and camera shake here. Voice timing and chat controls are in **Voice & proximity chat**. The game saves your preferences locally and starts each session with the microphone off.

## Controls

| Action | Input |
| --- | --- |
| Move and jump | WASD and Space |
| Walk more quietly | Hold Shift while moving |
| Aim | Mouse |
| Cast slots 1–4 | Left click, right click, Q, E or number keys 1–4 |
| Toggle local spell recognition | M or Enable voice casting |
| Toggle multiplayer open mic | V or Voice & proximity chat |
| Show scores and dungeon map | Hold Tab |
| Menu and options | Escape |
| Fullscreen | F11 |

Enable voice casting at the title screen and say a spell to see the recognition result without casting. In a match, saying an equipped name immediately casts it along the crosshair or on the caster. The HUD shows the four names and cooldowns. Menus pause solo practice. Network matches continue.

The listener focuses on your four equipped spells. **Fast** can cast from an early recognition result. If you notice unintended casts, press Escape and open **Options** → **Voice & proximity chat** → **Voice timing** to switch to **Confirmed**. Short alternatives for Ward and Storm are listed below.

| Say | Effect |
| --- | --- |
| Ember | Fast flaming bolt with 34 direct damage and a 2.8-metre blast |
| Frost Lance | Instant ray with 38 damage and a slow |
| Ward, Shield, Guard or Barrier | Block all damage for 2.25 seconds |
| Blink | Move up to 5.35 metres forward, stopping at walls |
| Volley | Fire five bolts dealing 15 damage each |
| Mend | Restore up to 32 health |
| Storm, Lightning or Thunder | Deal 31 damage and arc for 22 to a nearby enemy |
| Nova | Deal 42 damage and throw visible rivals within five metres away from you |
| Siphon or Drain | Steal up to 24 health from a target within 18 metres |
| Gust or Wind Blast | Launch rivals the farthest and deal 18 damage in a seven-metre cone |
| Haste or Speed | Break roots, clear frost and move 55% faster for four seconds |
| Meteor | Mark a spot within 18 metres. After 0.9 seconds, deal 58 damage and toss rivals high in a 3.75-metre radius |
| Fireball | Deal 52 direct damage with a 4.3-metre blast. Direct hits and close explosions launch rivals |
| Testicular Torsion, Torsion or Twist | Deal 12 damage and root a target for 1.25 seconds. They can still aim and cast |
| Big Head or Bobble Head | Deal 20 damage and enlarge a rival's head and hat for five seconds. Their hitbox stays the same |

Listener.exe uses the local Windows desktop English speech recognizer and default recording device. It sends spell IDs, input levels and status messages over loopback. Only the separate open mic feature transmits speech to the host. If the mic fails, check Windows microphone permissions for desktop apps, the default input device and an installed English speech pack. Keyboard and mouse casting work with voice disabled.

## Credits

The game features sounds by [TomMusic](https://tommusic.itch.io/free-fantasy-200-sfx-pack) and effects adapted from [gennai's Godot 4 Free VFX](https://github.com/kai777123/godot-4-free-vfx), the [Godot VFX Library](https://github.com/iHoshiii/Godot-VFX) and [GonchoMaster's Frozen shader](https://godotshaders.com/shader/hyper-status-frozen-ice-crust-that-creeps-up-any-mesh/). See Engine notices.txt for licenses.
