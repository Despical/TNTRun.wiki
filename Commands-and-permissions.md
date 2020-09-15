## Table of contents

- [Player Commands](#-player-commands)
- [Admin Commands & Permissions](#-admin-commands)
- [Basic Permissions](#basic-permissions)
- [Double Jump Permissions](#double-jump-permissions)

### Commands and permissions

```c#
[required argument] (optional argument)
```

#### 🔵 Player commands

| Command                 | Permissions | Description |
| :------:                | :---------: | :---------  |
| /tntrun join<br>[arena] | tntrun.join.%arena%<br>tntrun.join.* (all arenas) | Joins specified arena |
| /tntrun<br>randomjoin| Requires permission<br>**tntrun.join.*** to access<br>all arenas| Joins random arena|
| /tntrun stats<br>(player) | None | Shows your stats |
| /tntrun leave | None | Quits current game. You can<br>disable game quit in config.yml |
| /tntrun top<br>[statistic] | None | Shows TOP 10 players<br>of specified statistic |

#### 🔴 Admin commands

![Imgur](https://i.imgur.com/1EEeY8Y.png)
| Command | Permissions | Description | Valid<br>executors |
| :-----: | :---------: | :---------: | :----------------: |
| None | tntun.updatenotify | Notifies about<br> plugin update<br> on the join | Player |
| None | **tntrun.admin.sign.create**<br>(creating signs by hand)<br>**tntrun.admin.sign.break**<br>(destroying signs) | You can create or<br>break signs with<br>those permissions | Player |
| /tntrun create [ID] | tntrun.admin.create | Creates new<br> arena with<br> specified name | Player |
| /tntrun edit [arena] | tntrun.admin.edit | Opens setup<br>editor for the<br>existing arena | Player |
| /tntrun list | tntrun.admin.list | Prints list of<br> available arenas | Player/Console |
| /tntrun reload | tntrun.admin | Reloads all game<br> instances they<br> will be stopped.<br>Usage highly discouraged! | Player/Console |
| /tntrun delete [arena] | tntrun.admin.delete | Deletes specified<br> arena | Player/Console |
 
### Basic Permissions
Basic premissions are default permissions for games. Default permissions can be found<br> in **config.yml**
```yaml
Basic-Permissions:
  Join-Permission: "tntrun.join.<arena>"
  Full-Games-Permission: "tntrun.fullgames"
```

### Double Jump Permissions