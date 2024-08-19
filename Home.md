<div align="center">
  <h1 align="center">Documentation</h1>
  FastClusterPatcher is a Workaround for a FastCluster induced slowdowns, moving attached parts outside of the humanoid models
</div>

***
> [!NOTE]
> FastClusterPatcher should only be used on the client, it is not necessary to use it for the local character

## Members
### `.Patchers`
List of all created Patcher objects with keys as the attached humanoid model
```luau
print(Module.Patchers)

local TestRig = workspace.TestRig
local OldPatcher = Module.new(TestRig)

local Patcher = Module.Patchers[TestRig] -- references OldPatcher
```
***
## Functions

### `.new(HumanoidModel)`
Returns a `Patcher` object
```luau
local TestRig = workspace.TestRig
local Patcher = Module.new(TestRig)
```
***
### `.WaitForAccessoryWeld(Accessory)`
Returns an AccessoryWeld, yields for a maximum of a second by default
***
## Members [Patcher]
### `.Model`
[Model] -- Attached humanoid model

### `.Entities`
{BasePart} -- List of tracked entities
```luau
for _,v in pairs(Patcher.Entities) do
    print(v)
end
```

### `._ParentConnection`
[RBXScriptConnection] -- ParentConnection to detect if the model gets moved to nil

***
## Methods [Patcher]
### `:Add(Entity)`
Adds an entity to the Patcher object
```luau
local TestRig = workspace.TestRig
local Patcher = Module.new(TestRig)

local TestPart = Instance.new("Part")
local Weld = Instance.new("Weld")
Weld.Part0 = TestPart
Weld.Part1 = TestRig.Head
Weld.Parent = TestRig.Head

Patcher:Add(TestPart)
```

***
### `:Destroy()`
Cleans up the Patcher object
```luau
Patcher:Destroy()
```
> [!NOTE]
> Patchers are automatically cleaned, once the attached humanoid model is parented to nil (destroyed)





