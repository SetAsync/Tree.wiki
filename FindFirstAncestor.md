# FindFirstAncestor
FindFirstAncestor will go through the provided instance's ancestors until it finds one that meets your terms or it reaches a nil parent.

**Arguments**
|Argument|Type|Description|
|-|-|-|
|Object|[Instance](https://developer.roblox.com/en-us/api-reference/class/Instance)|The instance whose ancestors you are going through.|
|Terms|[Table](https://developer.roblox.com/en-us/articles/Table)|[A table of requirements. \[ View requirements documentation here. \]](https://github.com/SetAsync/Tree/wiki/Terms-Table)

**Returns**
|Name|Type|Description|
|-|-|-|
|Object|[Instance](https://developer.roblox.com/en-us/api-reference/class/Instance)|The ancestor which meets your terms, should one exist.|

If there is no ancestor which meets your terms, [false](https://developer.roblox.com/en-us/articles/Boolean) will be returned.