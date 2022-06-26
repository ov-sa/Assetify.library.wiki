## ━ What's the Objective?

Lua's only way to simulate `Arrays`, `Objects`, `Classes` is possible only via `Tables` which pretty much explains how worth it is. This custom modification of the built in `table` was essentially needed for us due to artifacts when trying to insert/remove/unpack/pack indexes with nil/false values. This issue is fixed in newer Lua versions; However MTA is bound to an older for compatibility reasons.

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
local string: result = assetify.timer:getType(
  timer: self
)

--Syntax #2:
local string: result = self:getType()
```

---

### ━ assetify.timer:create() (Shared)
##### @Objective: Creates a new timer.
```lua
local timer: cTimer = assetify.timer:create(
  function: exec,
  int: interval,
  int: executions,
  ~: ...arguments
)
```

---

### ━ assetify.timer:destroy() (Shared)
##### @Objective: Destroys an existing timer.
```lua
local bool: result = self:destroy()
```