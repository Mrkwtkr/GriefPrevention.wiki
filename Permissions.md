⚠️  This wiki page is for version 2.3.0.207 or newer, for older versions and 1.8.9 permissions check [this page](https://github.com/MinecraftPortCentral/GriefPrevention/blob/1.8.9/src/me/ryanhamshire/griefprevention/GPPermissions.java#L25), update if you can since there is no support for older versions. ⚠️ 

If you want to have a quickstart, there are 2 basic permissions you can give ```griefprevention.user``` to your players and ```griefprevention.admin``` to your staff.
Obviously these permissions are rather rough and if you want a more fine control read all permissions below and assign accordingly.

The recommended permission plugin is [LuckPerms](https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274), but it will also work with other ones like [PermissionsEX](https://forums.spongepowered.org/t/permissionsex-v2-0-api-5/6198).

### IMPORTANT
DO NOT give yourself ```*``` or ```griefprevention.*``` or it will break GP functionality.

Admins should only have ```griefprevention.admin``` and ```griefprevention.user```

If you alter any admin permissions while in-game, make sure you run /gpreload as GP caches various permissions for performance gains.

# Claims
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.claim.command.abandon | Allows to abandon claims |
| griefprevention.user.claim.command.abandon-all | Allows to abandon all claims |
| griefprevention.user.claim.command.abandon-top-level | Allows to abandon a claim and all its subdivisions |
| griefprevention.user.claim.command.cuboid | Allows to toggle cuboid claims mode |
| griefprevention.user.claim.command.list | Allows to list player claims |
| griefprevention.user.claim.command.basic-mode | Allows to use basic claim shovel mode |
| griefprevention.user.claim.command.give.book | Allows players to get a manual about claiming |
| griefprevention.user.claim.command.give.pet | Allows a player to give away a pet they tamed |
| griefprevention.user.claim.command.info.others | Allows to get information about others claims |
| griefprevention.user.claim.command.info.base | Allows to get information about claims |
| griefprevention.user.claim.command.info.teleport.others | Allows a user to use the teleport feature in claiminfo on other claims |
| griefprevention.user.claim.command.info.teleport.base | Allows a user to use the teleport feature in claiminfo |
| griefprevention.user.claim.command.name | Allows to set a claimname |
| griefprevention.user.claim.command.farewell | Allows to set a claim farewell |
| griefprevention.user.claim.command.greeting | Allows to set a claim greeting |
| griefprevention.user.claim.command.set-spawn | Allows to set claim spawn |
| griefprevention.user.claim.command.spawn | Allows to use claim spawn |
| griefprevention.user.claim.command.subdivide-mode | Allows to use subdivide shovel mode |
| griefprevention.user.claim.command.transfer | Allows to transfer own claims |
| griefprevention.user.claim.command.buy-blocks | Allows to buy claimblocks (needs economy plugin) |
| griefprevention.user.claim.command.sell-blocks | Allows to sell claimblocks (needs economy plugin) |
| griefprevention.user.claim.command.list-flags | Allows to list claim flags |
| griefprevention.user.claim.command.ban-item | Allows to ban items in claims |
| griefprevention.user.claim.command.unban-item | Allows to unban items in claims |
| griefprevention.user.claim.command.siege | Allows to use siege command |
| griefprevention.user.claim.command.inherit | Allows to toggle inheritance from parent claim |
| griefprevention.user.claim.create | Allows to create a basic claim |
| griefprevention.user.claim.cuboid.basic | Allows to create/resize basic claims in 3D mode |
| griefprevention.user.claim.cuboid.subdivision | Allows to create/resize subdivisions in 3D mode |
| griefprevention.user.claim.siege.immune | Can't be target of a siege |
| griefprevention.user.claim.visualize | Allows player to visualize their claims |
| griefprevention.user.claim.visualize.nearby | Allows player to visualize nearby claims |
| griefprevention.user.command.info.base | Allows to get information about self |
| griefprevention.user.command.info.others | Allows to get information about another player |

# Flags
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.claim.flag | Allows player to edit user-claim-flags in their own claim |
| griefprevention.user.claim.command.flag.base | Allows to use the claimflag command |
| griefprevention.user.claim.command.flag.debug | Allows to toggle claim flag debug mode  |
| griefprevention.user.claim.command.flag.player | Allows to use the claimflag for players command |
| griefprevention.user.claim.command.flag.group | Allows to use the claimflag for groups command |
| griefprevention.user.claim.command.flag.reset | Allows to use the claimreset command |

# Admin
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.admin.claim.command.adjust-claim-blocks | Allows to edit amount of bonus claim blocks |
| griefprevention.admin.claim.command.admin-mode | Allows to use admin claim shovel mode |
| griefprevention.admin.claim.command.clear |  |
| griefprevention.admin.claim.command.permission-group | Allows to use the claim command for group permissions |
| griefprevention.admin.claim.command.permission-player | Allows to use the claim command for player permissions |
| griefprevention.admin.claim.command.debug |  |
| griefprevention.admin.claim.command.delete.base | Allows to use the deleteclaim command  |
| griefprevention.admin.claim.command.delete.basic | Allows to delete basic claims |
| griefprevention.admin.claim.command.delete.admin | Allows to delete admin claims |
| griefprevention.admin.claim.command.delete-claims | Allows to delete all of another player's claims |
| griefprevention.admin.command.delete-admin-claims | Allows to delete all admin claims |
| griefprevention.admin.claim.command.list.admin | Allows to list admin claims |
| griefprevention.admin.command.set-accrued-claim-blocks | Allows to edit amount of accrued claim blocks |
| griefprevention.admin.command.restore-nature.base |  |
| griefprevention.admin.command.restore-nature.aggressive |  |
| griefprevention.admin.command.restore-nature.fill |  |
| griefprevention.admin.command.reload | Allows to reload GP |
| griefprevention.admin.claim.set-admin-flags | Allows to edit flags in an admin claim |
| griefprevention.admin.claim.list.basic | Allows to list all basic claims |
| griefprevention.admin.claim.flag | Allows to edit any flag |
| griefprevention.admin.flag-defaults | Allows to edit flag defaults |
| griefprevention.admin.flag-overrides | Allows to edit flag overrides |
| griefprevention.admin.claim.wilderness | Allows to edit wilderness claims |
| griefprevention.admin.claim.manage.options | Allows to set flags for players and groups |
| griefprevention.admin.claim.command.ignore.base | Allows to use the ignore claims command |
| griefprevention.admin.claim.command.ignore.basic | Allows to ignore basic claim flags |
| griefprevention.admin.claim.command.ignore.admin | Allows to ignore admin claim flags |
| griefprevention.admin.claim.command.ignore.wilderness | Allows to ignore wilderness claim flags |
| griefprevention.admin.claim.cuboid |  |
| griefprevention.admin.claim.resize.admin | Allows to resize admin claims |
| griefprevention.admin.claim.resize.admin.subdivision | Allows to resize admin claim subdivisions |
| griefprevention.admin.claim.resize.basic | Allows to resize basic claims |
| griefprevention.admin.claim.resize.basic.subdivision | Allows to resize basic claim subdivisions |
| griefprevention.admin.claim.override.resize |  |
| griefprevention.admin.claim.override.limit | Allows to ignore claimblock limit |
| griefprevention.admin.eavesdrop.signs |  |
| griefprevention.admin.command.unlock-drops |  |
| griefprevention.admin.no-pvp-immunity |  |

# Chat
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.chat.command.ignore | Allows to ignore players |
| griefprevention.user.chat.command.unignore | Allows to unignore players |
| griefprevention.admin.chat.command.list | Allows to list ignored players |
| griefprevention.admin.chat.command.separate | Allows to seperate players |
| griefprevention.admin.chat.command.unseparate | Allows to unseperate players |
| griefprevention.admin.chat.command.softmute | Allows to softmute players |
| griefprevention.admin.chat.not-ignorable | Player can't be ignored |
| griefprevention.admin.chat.spam-override | Player isn't affected by spam filter |
| griefprevention.admin.chat.eavesdrop | Player can see softmuted messages |

# Misc
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.command.help | Allows to you the view the help |

# Trust
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.claim.command.trust.access | Allows to add accessors |
| griefprevention.user.claim.command.trust.container | Allows to add containers |
| griefprevention.user.claim.command.trust.build | Allows to add builders |
| griefprevention.user.claim.command.trust.permission | Allows to add managers |
| griefprevention.user.claim.command.trust.list | Allows to list trusted players |
| griefprevention.user.claim.command.trust.remove | Allows to untrust players |
