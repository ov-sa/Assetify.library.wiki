## ━ What's the Objective?

Timer are useful when you've to repeat specific handler at some specified interval for `n` times. MTA's built in Timers are trash for direct usage especially if you've to pass arguments such as tables since by default **Arguments** aren't passed by reference. 

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("timer"))()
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
##### @Objective: Creates a new timer.
```lua
--Syntax #1:
local timer: cTimer = assetify.timer:create(
  function: exec
)

--Syntax #2:
local timer: cTimer = async(
  function: exec
)
```

---

### ━ assetify.timer:destroy() (Shared)
##### @Objective: Destroys an existing timer.
```lua
local bool: result = self:destroy()
```