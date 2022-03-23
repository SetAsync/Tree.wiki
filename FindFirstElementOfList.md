# FindFirstElementOfList
FindFirstElementOfList will go through the provided list of instances until it finds one that meets your terms or it reaches the end.

**Arguments**
|Argument|Type|Description|
|-|-|-|
|Instances|[Table](https://developer.roblox.com/en-us/articles/Table)|The list of instances to search through.|
|Terms|[Table](https://developer.roblox.com/en-us/articles/Table)|[A table of requirements. \[ View requirements documentation here. \]](https://github.com/SetAsync/Tree/wiki/Terms-Table)

**Returns**
|Name|Type|Description|
|-|-|-|
|Object|[Instance](https://developer.roblox.com/en-us/api-reference/class/Instance)|The instance which meets your terms, should one exist.|

If there is no instance which meets your terms, [false](https://developer.roblox.com/en-us/articles/Boolean) will be returned.