## ━ What's the Objective?

Most importantly for `Async` operation when you've plenty of executions to be performed on some heavy data which would cause infinite loop termination normally. Essentially its also needed by Async/Await functionality provided by the same module.

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("threader"))()
```

## ━ APIs

### ━ assetify.timer:getType() (Shared)
##### @Objective: Retrieve's instance's type.
```lua
--Syntax #1:
local bool: result = assetify.timer:getType(
  timer: self
)

--Syntax #2:
local bool: result = self:getType()
```

---

### ━ assetify.timer:create() (Shared)
##### @Objective: Creates a new thread.
```lua
--Syntax #1:
local timer: cTimer = assetify.timer:create(
  function: exec
)

--Syntax #2:
local timer: cThread = async(
  function: exec
)
```

---

### ━ assetify.timer:destroy() (Shared)
##### @Objective: Destroys an existing thread.
```lua
local bool: result = self:destroy()
```