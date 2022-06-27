
# Terms Table
A terms table is a list of "requirements" for an instance to have.
You can use these terms to distinguish what your target looks like, and have as many terms as you like.

Terms can read of an objects properties; it's color, it's name. You can also read of an object's children and it's other relating attributes.


### "Term Table"
A terms table is a list containing terms. Simple have a list.
```lua
local Terms = {} -- Empty for now!
```

### "Terms"
Terms are stored inside individual lists, this can be confusing as terms, which are lists, are then inserted to a term table, which is a list.
The first element of a term is the term type, the most common is `property`. This tells *tree* which logic to use and what kind of requirement you are stating. The rest of the elements inside this term are arguments required by your chosen term type.
It looks like this:
```lua
{"Property", "Name", "Model Name"}
```
In the above example `Property` is the requirement type. `Name` and `Model Name` are arguments for the requirement type. More available requirements are outlined shortly.

### Terms + Term Tables fitting together.
After you have your Term Table and chosen terms, you put them together like this:
```lua
local Terms = {
	{"Property", "Name", "Model Name"};
	{"Property", "ClassName", "Model"}
}
```


# Requirements
Requirements/terms are the things inside Term Tables. They are a set of rules you are checking for in instances. These are the available requirements.

**Property**
Arguments:
|Argument Name| Argument Description|
|--|--|
| Name|The name of the [property](https://roblox.fandom.com/wiki/Properties) you are checking for.|
| Value|The value you are expecting of the property.|

If no value is provided then each instance will only be required to have A value, you can do this for things like `Enabled` to script a system where you can disable anything from a tool. If you provide a Value then all instances must have the property and it must be of the provided value.

> Example Usage (Not including the term table):
> ```lua
> {"Property", "Name", "Model Holder"}
> ```

**Attribute**
Arguments:
|Argument Name| Argument Description|
|--|--|
| Name|The name of the [attribute](https://developer.roblox.com/en-us/articles/instance-attributes).|
| Value|The value you are expecting of the [attribute](https://developer.roblox.com/en-us/articles/instance-attributes).|

If no value is provided then each instance will only be required to have A value, you can do this to script a system which finds out if parts have a certain property, regardless of it's value. If you provide a Value then all instances must have the attribute and it must be of the provided value.
> Example Usage (Not including the term table):
> ```lua
> {"Attribute", "DealDamage", 56}
> ```

**Function**
Arguments:
|Argument Name| Argument Description|
|--|--|
| [Function(object) -> bool](https://developer.roblox.com/en-us/articles/Function)|A function which will be called for each object. It should take the object value as a paramater and return `True` if it is applicable.|


> Example Usage (Not including the term table):
> ```lua
>{"Function", function(X)
>    local MyFancySystem = require(script.MyFancySystem)
>    return MyFancySystem.IsApplicable(X)
>end}
> ```


**Tree**
This is the most complex requirement, using the `Tree` requirement you can check if an instance has other instances. You can use this to check if a model has a humanoid inside of it, you provide a function to use, such as "FindFirstChild" and then you provide a Term Table, by doing this you can check the children of an instance to make sure it's children abide by your Term Table.

![enter image description here](https://cdn.discordapp.com/attachments/917223043380686850/956337556436422666/unknown.png)

For example, the script is inside *Water* and we need to locate something with Flour in it. You could use a FindFirstAncestor with a tree and have the following Term Table:
```lua
{"Tree", "FindFirstChild", {
	{"Property", "Name", "Flour"}
}
```

...

There are two elements inside Tree, the function type and the terms table, which has terms inside of it.

The function type is the string version of one of the functions shown [here](https://github.com/SetAsync/Tree/wiki).
Here's an example for our cake.

```lua
local CakeModel = Tree.FindFirstAncestor(script, {
	{"Tree", "FindFirstChild", {
		{"Property", "Name", "Flour"}
	}}
})
```

Remember you can have as many terms inside term tables as needed.