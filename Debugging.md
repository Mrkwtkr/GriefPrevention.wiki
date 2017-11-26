GriefPrevention由权限驱动，世界中发生的每个动作都会经过特定权限的检查，如果你想弄清某个动作被阻碍的原因，或者需要消除阻碍，那么可以使用/gpdebug。

若要记录全部的权限检查，输入

`/gpdebug record`

若要记录特定用户全部的权限检查，输入

`/gpdebug record username`

完成需要记录的动作后，输入

`/gpdebug paste`

这会生成一个链接，此时双击即可查看输出信息。

下面给出了一个输出信息的示例 

https://gist.github.com/anonymous/929ceebb253f12b4dc9f238e940ffe76

