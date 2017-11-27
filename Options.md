选项是一种在权限系统中通过指定玩家/组配置插件的方式，这让你能对不同的玩家、组和世界等进行不同的设定。

## 选项概述

选项                                           | 默认值 | 描述 | 
-------------------------------------------------|---------------|--------------
```griefprevention.abandon-return-ratio-basic```       |   1.0         | 玩家废弃基础领地时领地方块的返还比例
```griefprevention.abandon-return-ratio-town```       |   1.0         | 玩家废弃城镇领地时领地方块的返还比例
```griefprevention.blocks-accrued-per-hour```    |   120         | 每小时获得的方块数，默认情况下，每个'活跃'的玩家每5分钟会获得6块。注意：玩家在上次发放后必须移动至少3格。若使用'wilderness-cuboids'，则默认数值为30720，即每5分钟1536块
```griefprevention.claim-create-mode```    | 0 | 玩家登入后默认的圈地模式（0 = 二维, 1 = 三维）
```griefprevention.create-claim-limit-basic```         |   20           | 每个玩家基础领地数量的最大值（0 = 无限制）
```griefprevention.create-claim-limit-town```         |   1           | 每个玩家城镇领地数量的最大值（0 = 无限制）
```griefprevention.create-claim-limit-subdivision```         |   10           | 每个玩家子区域数量的最大值（0 = 无限制）
```griefprevention.initial-claim-blocks```       |   100         | 新玩家初始的领地方块数。注意：若使用'wilderness-cuboids'，默认值为25600
```griefprevention.max-accrued-claim-blocks```   |   80000       | 已用方块数的上限，不会限制购买和管理赠送的方块数。注意：如果使用'wilderness-cuboids'，默认值为20480000
```griefprevention.claim-expiration-chest```     |   7           | 自动生成的箱子领地在多少天不活跃后会被删除
```griefprevention.claim-expiration-basic```    |   14          | 基础领地在多少天不活跃后会被删除
```griefprevention.claim-expiration-town```     |   14           | 城镇领地在多少天不活跃后会被删除
```griefprevention.claim-expiration-subdivision```     |   14           | 子区域在多少天不活跃后会被删除
```griefprevention.min-claim-level```<br>```griefprevention.max-claim-level```    |   0/255          | 一个领地可被创建的最小/最大高度
```griefprevention.min-claim-size-basic-x```<br>```griefprevention.max-claim-size-basic-x```    |   10/5000          | 基础领地在X轴方向上尺寸的最小/最大值
```griefprevention.min-claim-size-basic-y```<br>```griefprevention.max-claim-size-basic-y```    |   5/256          | 基础领地在Y轴方向上尺寸的最小/最大值
```griefprevention.min-claim-size-basic-z```<br>```griefprevention.max-claim-size-basic-z```    |   10/5000          | 基础领地在Z轴方向上尺寸的最小/最大值
```griefprevention.min-claim-size-town-x```<br>```griefprevention.max-claim-size-town-x```    |   32/10000          | 城镇领地在X轴方向上尺寸的最小/最大值
```griefprevention.min-claim-size-town-y```<br>```griefprevention.max-claim-size-town-y```    |   32/256          | 城镇领地在Y轴方向上尺寸的最小/最大值
```griefprevention.min-claim-size-town-z```<br>```griefprevention.max-claim-size-town-z```    |   32/10000          | 城镇领地在Z轴方向上尺寸的最小/最大值
```griefprevention.max-claim-size-subdivision-x```    |   1000          | 子区域在X轴方向上尺寸的最大值
```griefprevention.max-claim-size-subdivision-y```    |   256          | 子区域在Y轴方向上尺寸的最大值
```griefprevention.max-claim-size-subdivision-z```    |   1000          | 子区域在Z轴方向上尺寸的最大值

注意：选项仅在服务器启动期间设定，如果你在启动后进行了修改，你**必须**执行`/gpreload`才能应用改动。

## 权限插件示例

### LuckPerms

`/lp user/group <用户|组> meta set <选项> <值> [服务器] [世界]`