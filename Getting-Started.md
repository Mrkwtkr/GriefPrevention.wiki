:warning: 在此页面，我们将逐步介绍如何在你的Sponge服务器上使用GriefPrevention，请确保你运行GriefPrevention的是一个**Sponge**服务器，而不是一个**Bukkit**服务器。:warning: 

## 准备开始

### 需求

* 一个权限管理插件（我们推荐[LuckPerms](https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274)，但其他的如PermissionsEx或许也有效）
* 一个[最新版](https://www.spongepowered.org/downloads)的Sponge

### 安装

在我们的[官方下载页面](https://files.minecraftforge.net/maven/me/ryanhamshire/griefprevention/)获取最新版的GriefPrevention文件，确保你选择了正确的Minecraft版本，并且保持更新！下载完成后将其放入你服务器的mods文件夹。

现在先将你的服务器启动一次，以生成全部的配置文件，你可以输入`/sponge plugins`来检查GriefPrevention是否成功被加载。在这之后，你就可以关闭服务器并开始配置工作了

### 配置

所有配置文件都能在服务器配置路径中的`griefprevention`文件夹找到。

```
config/
└── griefprevention/
    ├── GlobalPlayerData/
    ├── Logs/
    ├── worlds/
    │   ├── minecraft/
    │   │   ├── overworld/
    │   │   │   ├── world/
    │   │   │   │   ├── ClaimData/
    │   │   │   │   └── world.conf
    │   │   │   └── dimension.conf
    │   │   └── other...
    │   └── global.conf
    ├── _schemaVersion
    ├── bannedWords.txt
    ├── messages.conf
    └── softMute.txt
```

你可以在配置文件中改变诸多设定，对于每条选项的作用，文件都中有详细的注释以保证清晰明了，共有三种类型的配置:

* 全局
* 维度
* 世界

全局配置文件会影响一个服务器全部的世界和维度，默认的配置均为此级别。维度配置文件用于影响指定的维度或世界组，这类的配置会覆盖全局配置文件。世界配置文件仅用于修改单独的世界，世界配置会覆盖维度和全局配置。若要启用维度或世界配置，你需要在待激活的配置中设定`config-enabled=true`。

领地数据存放于领地所在维度对应的文件夹中，举例来说，所有的主世界领地储存在`config/griefprevention/worlds/minecraft/overworld/world/ClaimData`中。

默认情况下，所有世界的玩家数据存放于GriefGrevention配置文件夹根目录下的´GlobalPlayerData´中，如果你在`global.conf`中设定了`use-global-storage=false`，那么每个维度会单独储存玩家数据，这会使已用方块数变为每个维度单独统计，并且会与玩家在特定维度内花费的时间相关联。

除此以外，你还需要用你的权限系统设定一些选项，详情可查阅[选项页面](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Options)。
 
### 权限节点

在正确安装了GriefPrevention后，你需要给你的玩家认领土地的权限，这些权限默认是不提供的。基础的设置仅需要`griefprevention.user`，对于管理组设置，可使用权限节点`griefprevention.admin`。

如果你需要更细致的权限调整，你可以[在此](https://github.com/MinecraftPortCentral/GriefPrevention/blob/bleeding/src/me/ryanhamshire/griefprevention/permission/GPPermissions.java)找到所有的权限节点，若想查看全部指令的权限节点及其用途，亦可[在此](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions)查阅。

若要将上述权限节点应用于LuckPerms，可运行以下指令

```
/lp group <defaultgroup> permission set griefprevention.user
```

其中´defaultgroup´需使用玩家默认的组名，如果不存在，请使用"default"。
