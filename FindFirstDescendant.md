# FindFirstDescendant
FindFirstDescendant will go through the provided instance's descendants until it finds one that meets your terms or it reaches the end.

**Arguments**
|Argument|Type|Description|
|-|-|-|
|Object|[Instance](https://developer.roblox.com/en-us/api-reference/class/Instance)|The instance whose descendants you are going through.|
|Terms|[Table](https://developer.roblox.com/en-us/articles/Table)|[A table of requirements. \[ View requirements documentation here. \]](https://github.com/SetAsync/Tree/wiki/Terms-Table)

**Returns**
|Name|Type|Description|
|-|-|-|
|Object|[Instance](https://developer.roblox.com/en-us/api-reference/class/Instance)|The descendant which meets your terms, should one exist.|

If there is no descendant which meets your terms, [false](https://developer.roblox.com/en-us/articles/Boolean) will be returned.