## ━ What's the Objective?

Often times handlers have to be executed at specific period; For instance, you may want to perform some special task right after Assetify's library or modules are loaded/unloaded etc Or you may simply want to schedule the handlers and boot them all together at your own specific period for some special purpose. Exactly why `scheduler` exists!

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("scheduler"))()
```

## ━ APIs

### ━ assetify.execOnLoad() (Shared)
##### @Objective: Executes specified function as soon as the library gets loaded.
```lua
local bool: result = assetify.execOnLoad(
  function: execFunc
)
```

---

### ━ assetify.execOnModuleLoad() (Shared)
##### @Objective: Executes specified function as soon as the library's modules gets loaded.
```lua
local bool: result = assetify.execOnModuleLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduleExec.execOnLoad() (Shared)
##### @Objective: Schedules an execution to be fired as soon as the library gets loaded.
```lua
local bool: result = assetify.scheduleExec.execOnLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduleExec.execOnModuleLoad() (Shared)
##### @Objective: Schedules an execution to be fired as soon as the library's modules gets loaded.
```lua
local bool: result = assetify.scheduleExec.execOnModuleLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduleExec.boot() (Shared)
##### @Objective: Boots up all scheduled executions.
```lua
local bool: result = assetify.scheduleExec.boot()
```