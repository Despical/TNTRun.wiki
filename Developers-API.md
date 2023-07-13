## Table of contents
- [TNT Run API](#tnt-run-api)
- [Retrieving Players Statistics](#retrieving-players-statistics)
- [Sorted Statistics of All Time](#requesting-sorted-statistics-of-all-players)
- [Available Statistic Types](#available-statistic-types)

### TNT Run API
The project isn't in the Central Repository yet, so specifying a repository is needed.<br>

<details>
<summary>Maven dependency</summary>

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```
```xml
<dependency>
    <groupId>com.github.Despical</groupId>
    <artifactId>TNTRun</artifactId>
    <version>2.3.4</version>
    <scope>compile</scope>
</dependency>
```

</details>

<details>
<summary>Gradle dependency</summary>

```
repositories {
    maven { url 'https://jitpack.io' }
}
```
```
dependencies {
    compileOnly group: "com.github.Despical", name: "TNTRun", version: "2.3.4";
}
```
</details>


### Retrieving Players Statistics
You can easily get online players stats using StatsStorage class.

#### Example:
```java
    public int getWins(Player p){
        return StatsStorage.getUserStats(p, StatsStorage.StatisticType.WINS);
    }
```

### Requesting Sorted Statistics of All Players
To access sorted statistics HashMap with players you must call it from StatsStorage class.

#### Example:
```java
    public void printStats(StatsStorage.StatisticType statistic){
        Map<UUID, Integer> statsMap = StatsStorage.getStats(statistic);
        UUID[] uuidsArray = (UUID[]) StatsStorage.getStats(statistic).keySet().toArray();

        for (int i = 0; i < 10; i++){
            Bukkit.broadcastMessage("#" + i + " UUID: " + uuidsArray[i] + ", stats: " + statsMap.get(uuidsArray[i]));
        }
    }
```

### Available Statistic Types

| Statistic name (enum) | Statistic identifier<br>(string) (for<br>advanced things) | Persistent | Description |
| :-------------------: | :-------------------------------------------------------: | :--------: | :---------: |
| WINS | wins | true | Wins <br>amount |
| LOSES | loses | true | Loses <br> amount |
| GAMES_PLAYED | gamesplayed | true | Total games<br>played |
| COINS | coinsearned | true | Total earned <br>coins |
| LONGEST_SUVIVE | longestsurvive | true | Longest survive<br>time |
| LOCAL_SURVIVE| local_survive | false | In-game current<br>survive time |
| LOCAL_COINS | local_coins | false | In-Game current<br>coins amount |
| LOCAL_DOUBLE_JUMPS | local_double_jumps | false | In-Game current<br>double jump amount |