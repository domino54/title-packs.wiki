![PursuitPROAvert.jpg](http://dominolink.aq.pl/common/PursuitPROAdvert.jpg)

### What is PursuitPRO?
**PursuitPRO** is 5vs5 teams competitive variation of the **[regular Pursuit mode](https://github.com/domino54/title-packs/wiki/TrackMania²-Pursuit)**, where players can interact with other cars. Teams receive tasks: be the Police or Thieves. Mode supports [matchmaking](http://doc.maniaplanet.com/dedicated-server/matchmaking.html).

At the beginning of the match one of the teams join the **Police** forces and other start to escape as **Thieves**. Thieves receive **10 seconds** to drive away from spawn, then Police appears. Police has to **catch all the Thieves** to win the round and Thieves can win only when **time reach the limit**. To catch a Thief, just drive through him. Caught Thief is **forced to spectate** match. Also, when someone is caught **time limit shortens** to give Thieves team advantage.

While the Police can respawn without limits, Thieves have to wait **15 seconds standing still**. The match is over when one of the teams win **3 rounds**.

**PRO tips:**
- Blinking lights at bottom of the screen represent that you're in the Police team. Icons near scores also display tasks of the teams.
- Turn other cars visible! (Press **O** to change visibility.)
- Turn the names on to realise in which team other players are. (Press **~** to change visibility.)
- Make sure you turned on **Show all opponents** option in ManiaPlanet launcher.
- Bind **Freelook** (rear camera view) to any key to to see opponents from behind you.
- You can quickly remind the basic rules in **Pause > Help** menu.

Mode is created by **domino54** from Poland. Contact me via ManiaPlanet forum (en/pl only): https://forum.maniaplanet.com/ucp.php?i=pm&mode=compose&u=5031

---

### Download
*Coming soon!*

---

### Scoring
* **+1** when someone is caught and you're alive Thief. **+1** Sv in scores table.
* **+2** for catching a Thief as the Police. **+1** Cp in scores table.
* **+5** for being alive Thief when time reach the limit.

In scores table "Sv" means survival and "Cp" captures. Survival and capture stats in scores table are reset after round end. When map is over, these columns show summary of points from all previous rounds.

---

### Build a map
To build a map, just follow these instructions:
* Just build open complicated track with hidden or hard to find finish.
* Use multilap start instead open track start, if you want. Players wont respawn when they finish a lap.
* Border your map with something tall (eg. mountains) to prevent players going outside.
* Fill or avoid areas, where players can glitch under block or out of map.
* Don't place turbos in two way roads - players won't slow down when driving from opposite direction.
* Don't make hard to reach spots. Better create many easy ones and wide spaces between them.
* 64x64 Stadium base is way too big. Trust me.
* Use **[OffZonePlacing]()** editor plugin to select special areas on your maps that respawn players driving into them to avoid going outside.

---

### Settings

* `S_MapPointsLimit` `3` <br> Amount of team points required to win a map.
* `S_SafePhaseDuration` `10` <br> Time before Police team can spawn.
* `S_TimePerThief` `60` <br> Every time someone is caught, the time limit changes in specific way. Basically, script cuts time limit to Thieves amount x 60 seconds. If time is smaller than new value, it's just kept unchanged. Time per Thief can be changed in game mode settings.
* `S_ResetScoreLeavers` `True` <br> When whis option is on, all spectators and players that left the game got their scores set back to 0.
* `S_CompetitiveMode` `False` <br> Set mode as casual or competitive. When casual, match starts when in both teams there is at least one player. When in competitive, warm up is enabled and game won't start until in both teams 5 players are ready.
* `S_MinPlayersNb` `5` <br> Required amount of players in competitive mode.
* `S_PauseBetweenRound` `5` <br> Waiting time when round ends.
* `S_WarnWhenSpectating` `True` (hidden) <br> Send chat message when someone goes into spectator mode.
* `S_CustomLayersURLs` `""` (hidden) <br> Addresses of the online custom manialink interface layers split with spaces. Put URLs or manialink names to attach them to the interface.
* `S_UsePlayerClublinks` `False` (hidden) <br> Set True, if you want to use clublinks. Note: At the moment clublinks can crash game client, be careful.
* `S_NbPlayersPerTeamMax` `5` (hidden) <br> Maximum amount of players in matchmaking.
* `S_NbPlayersPerTeamMin` `5` (hidden) <br> Minimum amount of players in matchmaking.

---

### Mechanics

#### Hitbox
In Pursuit thing called hitbox doesn't really exist. Currently Pursuit is using the Cylinder Hitbox library to detect "collisions". From script point of view, players are just wide, short cylinders (discs), which shape depends on the car rotation. The catch is realized when these cylinders overlap themselves.

#### Display delay
As you probably know TrackMania has a little visual delay. I managed to reduce it to minimum with changing two script variables (UiRounds and UiLaps) to True. With this, the lag almost doesn't exists. Anyway keep in mind that not everything you see as catch can be received by the server.

#### Finish is respawning players
If someone pass all checkpoints and drives throuh finish he is respawned. I can't avoid it any way. Instead, you can put multilap start on the map, which disables the ability to finish a track op place huge amount of checkpoints.

#### Safe time
Every time you respawn, you have 3 seconds safe time (after "321Go") disabling interaction with other players. This allows Thieves to respawn without pression, that AFK Police can catch them. This affects Police too - they can't catch anyone for the first seconds after respawn.

#### Going outside of the map
If anyone go outside of the editor construction area, he is respawned automatically. If anyone fall under the map using a glitch or bug, he is respawned too. Respawned players are forced to to spectate if in Thieves team.