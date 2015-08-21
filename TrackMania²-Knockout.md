### What is Knockout?
It's a Rounds & Laps gamemode combined in one script, with KO system. Knockout starts after previous one's end, if there are at least 2 players on the server. The most important rules are kept! One Knockout can be played on several maps using both Round and Laps modes!

**Warning:** The mode doesn't allow players to leave the server/switch to spectator - players doing that are removed from the racing list until next Knockout begins.

Mode is created by **domino54** from Poland. Contact me via ManiaPlanet forum (en/pl only): https://forum.maniaplanet.com/ucp.php?i=pm&mode=compose&u=5031

---

### Rounds Mode rules (non-multilap maps)
At the map beginning all players join the Knockout.
Every round end the slowest player or all DNFs are KO (they aren't forced to spectate, they're just not spawning). Players are noticed about the round winner (first player to reach finish line) with status message on top of the screen.
If someone gives up (press Delete) he gets KO and all players, that finished map are safe (DNFs are KO too).
The rounds amount on map can be infinite or fixed. When fixed, after N rounds Knockout continues on next map. Next map can be in both Rounds or Laps mode.

---

### Laps Mode rules
All players are spawned at the start of the map.
Each lap, when the player in front of last guy cross finish line, last player is KO (except if first player doubled at least 2 players, KO isn't forced to spectate, he's just not spawning). Players are noticed about next lap with status message on top of the screen.
If someone gives up (press Delete) he gets KO and all players are safe when first player passes next lap.
The laps amount on map can be infinite or fixed. When fixed, after N laps Knockout continues on next map. Next map can be in both Rounds or Laps mode.

---

### Additional functions
Players gain points for surviving KOs of other players - 1 point for each racing player when someone is KO.
During both Laps and Rounds players that are still racing are dynamically sorted in ranking exactly like in original Laps mode, by amount of checkpoints passed and the time. At the round/map end players are sort by points amount back.
In Laps mode current player times are shown in ranking.
While playing, in ranking all racing players have white cards and all others (including spectators) are black.
Each round end players, that are still racing are colorized: green if they pass to the next round and red if they are KO.
When someone gives up, status message is displayed on screen.

---

### Settings

`S_RoundsPerMap`

Amount of maps on each map. If set 0 or below rounds are infinite. Otherwise map is played n rounds and after that Knockout continues on the next map.

`S_ForceLapsNb`

Set number of laps. If set 0 or below laps are infinite. Otherwise players can drive n amount of laps, then Knockout continues on the next map. Players that don't finish after timeout aren't KO.

`S_AdminHoldStart` (hidden)

Setting it True will prevent server from starting the next Knockout, until it's set back to False (server stay in "Waiting for players" mode with Time Attack minigame).

`S_AdminSetPause` (hidden)

Setting it True will pause mode before the next round until it's sat back to False. Pause is actually Time Attack minigame that can be played also by KO players. Players are sort by the fastest time and after resuming the mode everything goes back to normal.

---

# Changelog
### v1.3
* Added Update Checker library: display notification if any script used by the mode has available update on my GitHub! Checks for update always when new map begins.
* New Laps knocking system: last player is KO, when someone in front of him cross finish line.
* Fixed most bugs.

### v1.2
* Added ability to hide multilap info when at least 1 lap is forced.
* Added default XmlRpc callbacks in Time Attack (waiting for players & pause).
* It's possible to force a custom manialink interface through a setting.
* Added "Kick" in ranking for Laps mode, "Give up" and "Kick" are now translated.
* (Experimental) DoubleKO mode - knock 2 players until setting value is reached (default: 20).
* Better time difference in ranking for Laps mode (colors, time is cut to seconds)
* Fix: Players could give up (Delete) after finishing a race.

### v1.1
* Unlimited Rounds & Laps support (defaut, set rounds per map and/or force laps to 0 to activate).
* Added "Give up" in scores table for players that gave up.
* Translations library suport (get it on my GitHub).
* Added mode description (in help window).
* Added mode status message (in server join window, shows players count).
* XmlRpc callbacks for KOPlayerAdded, KOPlayerRemoved, KOSendWinner.
* Hide previous time and best time.
* Laps: instead players times score table displays time difference with the leader.
* Round ends instantly when last player reaches the finish line.
* Default finish timout is now 20 seconds.
* Fixed color not changing to default after pause Time Attack start.
* Fixed multilap races extreme knocking issues.

### v1.0
* Initial release.