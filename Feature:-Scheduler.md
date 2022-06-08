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