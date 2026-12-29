# Apex Arena — known behaviour notes (v1.27.4 delivery)

Kept next to the delivery artefacts so a later question about King of the Hill
finds the answer without re-reading the code.

## King of the Hill

1. **The hill only counts while exactly one team is inside the zone.**
   `arena.gd` `_event_tick(delta)`:
   ```
   if int(in_zone[1]) > 0 and int(in_zone[2]) == 0:
       _koth_time[1] += delta
   elif int(in_zone[2]) > 0 and int(in_zone[1]) == 0:
       _koth_time[2] += delta
   ```
   With five bots on the map the other team is in the zone most of the time, so
   the header counter stalls and reads like a broken timer. It is a design rule,
   not a timer bug: the accumulation is real seconds (frame delta), never frames.
   If this is ever tuned, the options are to keep counting while contested, or
   to count only the team with more players inside.

2. **The zone has no ground marker.** A player is told to hold the centre but
   nothing on the floor shows where the centre is. Drawing a ring or disc at
   `_koth_zone_pos` would fix that.

## Timer audit (for the record)

- KOTH hold time and the 180-second event clock both accumulate the frame delta
  passed to `_process(_delta)`: real seconds.
- TDM has no timer (kills only); CTF has no timer of its own.
- Banners, pickup respawn, the 10-second return to the menu: SceneTree timers,
  wall-clock seconds.
- Weapon and ability cooldowns: `Time.get_ticks_msec()`, wall clock.
- Nothing in a match counts frames, so a high-refresh monitor cannot shorten a
  match.

## Android signing

`export_presets.cfg` used to carry `package/signed=false`, which is why every
APK before v1.27.4 was unsigned and Android refused to install it. The preset
now signs with `android/apexarena.keystore` (alias `apexarena`, credentials in
`android/KEYSTORE.txt`), so every future export is signed with the same key and
installs over the previous build.

## v1.31.0 notes

1. **No block-built fighters.** player.gd used to build a box body and then the
   humanoid model on top; the boxes were hidden only in the physics loop, so any
   path with processing off (the MY PROFILE preview) drew both. The block body is
   deleted. `_set_body_visible()` is the only place that shows or hides a body,
   and `_build_fallback_body()` (rounded capsules and spheres) is used only when a
   character's GLB is missing.

2. **Battle Royale drops are spread over the map.** `pick_spawn()` returns
   `_br_scatter_spawn()` in BR: a shuffled grid with more cells than fighters, one
   fighter per cell, 5 m jitter, everyone facing the centre. Before this, every bot
   spawned on a 30 m ring around the player and the whole field landed in one
   corner. The ring is still the rule in the other modes.

3. **Bots think 12 times a second.** `bot.gd AI_STEP = 0.08`. The accumulated step
   is passed to the brain, so every timer in it still runs on real seconds.
   Measured on a 1-core headless box, 50-player BR: 82.8 ms/frame before
   (script 19.7 + physics 63.1), 25.4 ms/frame after (script 1.7 + physics 23.8).

4. **Touch: dragging off a button is a look drag.** A finger that lands on a
   button and slides more than `DRAG_OFF_PX` (14 px) releases the button and
   becomes a look finger, so you can aim with the same thumb that is on FIRE.
   Buttons and the look area were already separate fingers; the harness proves
   four at once (stick + fire + look + reload).
