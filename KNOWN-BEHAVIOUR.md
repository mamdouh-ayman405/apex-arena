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
