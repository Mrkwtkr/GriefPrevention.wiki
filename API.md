# 入门指南

此维基百科将指引你如何为自己的Sponge插件添加和使用GriefPrevention的开发者API。
为了应用此部分的信息，你应当已具备基于Sponge API开发Java插件的基础知识。
如果你是初次接触Sponge API，详情可查阅[Sponge文档](https://docs.spongepowered.org/master/en-GB/plugin/index.html).

## Gradle
Sponge与Forge开发者应该很熟悉Gradle，因为在开发插件/模组时有过使用。

### build.gradle
下方给出了你build.gradle中指向GP API v0.8的仓库和依赖的块的示例。
```java
repositories {
    jcenter()
    maven {
        name = "Sponge"
        url = "http://repo.spongepowered.org/maven"
    }
    maven {
        name = "Forge"
        url = "http://files.minecraftforge.net/maven"
    }
}
dependencies {
    compile('org.spongepowered:spongeapi:5.1.0')
    compile('me.ryanhamshire:griefprevention:1.10.2-4.0.1.451:api')
}
```

## Sponge API

### 插件注释
如果你正在开发一个与GriefPrevention作用的插件,你必须将其作为依赖项包含在你的`@Plugin`声明中。
```java
@Plugin(
    id = "gpapiexample",
    name = "My GP Addon",
    version = "1.0.0",
    description = "The best addon to the greatest protection plugin ever conceived",
    authors = {"bloodshot"},
    dependencies = {
        @Dependency(id = "griefprevention", version = "4.0.1")
    })
```

### 创建一个实例
插件主类示例:
```java
import me.ryanhamshire.griefprevention.GriefPrevention;
import me.ryanhamshire.griefprevention.api.GriefPreventionApi;
import org.spongepowered.api.event.game.state.GamePostInitializationEvent;

import java.util.Optional;

/* Insert @Plugin annotation from above example */
public class MyAddon {

    private static MyAddon instance;
    private static GriefPreventionApi griefPrevention;

    @Listener
    public void onPostInitialization(GamePostInitializationEvent event) {
        instance = this;
    	MyAddon.griefPrevention = GriefPrevention.getApi();
    }
    
    public static MyAddon getInstance() {
    	return instance;
    }
    
    public GriefPreventionApi getGriefPrevention() {
    	return griefPrevention;
    }
}
```

### 使用GriefPrevention API
使用GP API创建并储存一个领地的方法示例：
```java
import me.ryanhamshire.griefprevention.api.claim.Claim;
import me.ryanhamshire.griefprevention.api.claim.ClaimResult;
import me.ryanhamshire.griefprevention.api.claim.ClaimType;

public class MyClaimMaker {

    public static final MyAddon INSTANCE = MyAddon.getInstance();
    public static final GriefPreventionApi GP_INSTANCE = INSTANCE.getGriefPrevention();
    
    public static Optional<Claim> createBasicClaim(World world, Vector3i lesserBound, Vector3i greaterBound, UUID owner, boolean cuboid) {
        // Create a ClaimResult by supplying the required data
        ClaimResult claimResult = Claim.builder()
                                  .type(ClaimType.BASIC)
                                  .world(world)
                                  .bounds(lesserBound, greaterBound)
                                  .cause(Cause.source(INSTANCE).build())
                                  .owner(owner)
                                  .build();
        // Return the Claim object from the result, if sucessful
        return claimResult.successful() ? claimResult.getClaim() : Optional.empty();
    }
}
```