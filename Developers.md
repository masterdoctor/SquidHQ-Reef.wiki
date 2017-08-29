# SquidHQ Reef | Developer API
SquidHQ Reef has deprecated the main API in favor of it's own, which is documented here.

* [Including SquidHQ Reef in your project](https://github.com/masterdoctor/SquidHQ-Reef/wiki/Developers/#including-squidhq-reef-in-your-project)
* Getting an instance
* API Methods
    * Checking if a player is using SquidHQ
    * Getting a list of players using SquidHQ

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
SquidHQ Reef's API uses the Bukkit `RegisteredServiceProvider` API.