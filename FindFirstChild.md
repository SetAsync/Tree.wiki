# FindFirstChild
FindFirstChild will go through the provided instance's children until it finds one that meets your terms or it reaches the end.

**Arguments**
|Argument|Type|Description|
|-|-|-|
|Object|[Instance](https://developer.roblox.com/en-us/api-reference/class/Instance)|The instance whose children you are going through.|
|Terms|[Table](https://developer.roblox.com/en-us/articles/Table)|[A table of requirements. \[ View requirements documentation here. \]](https://github.com/SetAsync/Tree/wiki/Terms-Table)

**Returns**
|Name|Type|Description|
|-|-|-|
|Object|[Instance](https://developer.roblox.com/en-us/api-reference/class/Instance)|The child which meets your terms, should one exist.|

If there is no child which meets your terms, [false](https://developer.roblox.com/en-us/articles/Boolean) will be returned.