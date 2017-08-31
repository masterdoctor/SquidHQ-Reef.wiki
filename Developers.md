# SquidHQ Reef | Developer API

* [Including SquidHQ Reef in your project](#including-squidhq-reef-in-your-project)
* [Getting an instance](#getting-an-instance)
* [API Methods](#api-methods)
    * [Checking if a player is using SquidHQ](#checking-if-a-player-is-using-squidhq)
    * [Getting a list of players using SquidHQ](#getting-a-list-of-players-using-squidhq)

***


SquidHQ Reef has deprecated the main API in favor of it's own, which is documented here.

## Including SquidHQ Reef in your project
You can include SquidHQ by adding the JAR (from releases) or you can use the Clout Team Maven repository by adding it to your `pom.xml`.
```xml

    <repositories>
        <!-- Clout Team Repository -->
        <repository>
            <id>clout-team</id>
            <url>http://nexus.clout-team.com/repository/clout-team/</url>
        </repository>
    </repositories>
    <dependencies>
        <!-- SquidHQ -->
        <dependency>
            <groupId>com.clout-team.sam</groupId>
            <artifactId>SquidHQ</artifactId>
            <version>1.0.1-Reef</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```

## Getting an instance
**IMPORTANT:** Before doing this, you need to add "SquidHQ" as a dependency in your `plugin.yml` (`depend: [SquidHQ]`).  
  
SquidHQ Reef's API uses the Bukkit `RegisteredServiceProvider` API so you need to get the `ReefAPI` provider.  
You can use the following method (Vault-API style):
```java
    private ReefAPI reefAPI;

    private boolean setupReefAPI(){
        RegisteredServiceProvider<ReefAPI> reefAPIRegisteredServiceProvider = getServer().getServicesManager().getRegistration(ReefAPI.class);
        reefAPI = reefAPIRegisteredServiceProvider.getProvider();
        return reefAPI != null;
    }
```
and then just check it in your plugin's `onEnable()`:
```java
public void onEnable(){
        if(!setupReefAPI()){
            getLogger().severe(String.format("[%1$s] - %1$s has been disabled because the SquidHQ plugin could not be found.", getDescription().getName()));
            getServer().getPluginManager().disablePlugin(this);
            return;
        }

        // TODO: plugin onEnable() code here.
}
```

## API Methods
So now - how to actually interact with the API :smile:  
You can access the generated Javadoc for this project here: http://sam.clout-team.com/projects/squidhq-reef/docs/

### Checking if a player is using SquidHQ
```java
reefAPI.isUsingSquid(player);
```
**Parameters:** player (`UUID`/`Player`) - *The Player object or their UUID.*  
**Returns:** `boolean` - *Whether or not the player is using SquidHQ*


### Getting a list of players using SquidHQ
```java
reefAPI.getSquidPlayers();
```
**Parameters:** None  
**Returns:** `Set<UUID>` - *A set containing the UUIDs of the players using SquidHQ.*