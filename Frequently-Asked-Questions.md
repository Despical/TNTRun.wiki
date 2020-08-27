## Table of contents
- [Limitation of liability disclaimer](#limitation-of-liability-disclaimer)
- [What versions do support TNT Run?](#supported-versions-of-tnt-run)
- [Players can't join through signs](#players-cant-join-through-signs)
- [What are scoreboard variables?](#scoreboard-variables)

### Limitation of liability disclaimer

**TNT Run** plugin **SHOULD BE RUN** on a separate world when using it on<br> multi-mode servers like Factions, Survival, SkyBlock etc.

#### What TNT Run modifies in the world:
- Visibility of players in the world
- **Might not be compatible with other minigames (game behavior may broke)**

![Imgur](https://i.imgur.com/euE1SG5.png)

#### Supported versions of TNT Run
Supported versions are currently 1.12-1.16.2. If your plugin doesn't startup and<br>you don't have this version you're receiving this message:
```php
_   _           _                                                    _                _
 | \ | |   ___   | |_     ___   _   _   _ __    _ __     ___    _ __  | |_    ___    __| |
 |  \| |  / _ \  | __|   / __| | | | | | '_ \  | '_ \   / _ \  | '__| | __|  / _ \  / _` |
 | |\  | | (_) | | |_    \__ \ | |_| | | |_) | | |_) | | (_) | | |    | |_  |  __/ | (_| |
 |_| \_|  \___/   \__|   |___/  \__,_| | .__/  | .__/   \___/  |_|     \__|  \___|  \__,_|
                                       |_|     |_|
Your server version is not supported by TNT Run!
Sadly, we must shut off. Maybe you consider changing your server version?
```

#### Players can't join through signs
This is a very common problem in every minigame plugin.<br><br>
It's **caused by spawn protection** feature in vanilla Minecraft.<br><br>
To disable this go to **server.properties** and change **spawn-protection** value to **0**.<br><br>
![Imgur](https://i.imgur.com/1yBT5f0.png)

#### Scoreboard variables
| Variable | Description | Requirements |
| :------: | :---------: | :----------: |
| %min_players% | Minimum players size | None |
| %max_players% | Maximum players size | None |
| %players% | Size of players in arena | None |
| %time% | Current arena timer (ex. 10 seconds<br> before start) | None |
| %formatted_time% | Formatted above-mentioned<br>placeholder (ex. 0m10s) | None |
| %mapname% | Name of the map | None |
| %coins_earned% | Current coins amount of player in-game | None |
| %double_jumps% | Current double jumps amount of player in-game | None |
| [All PlaceholderAPI<br>placeholders](https://www.spigotmc.org/wiki/placeholderapi-placeholders/) | Every placeholder supported by PAPI | [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) |
