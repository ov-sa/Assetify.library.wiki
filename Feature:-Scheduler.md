## ━ What's the Objective?

Often times handlers have to be executed at specific period; For instance, you may want to perform some special task right after Assetify's library or modules are loaded/unloaded etc or you may simply want to schedule the handlers and boot them all together at your own specific period for some special purpose. Exactly why `scheduler` exists!

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("scheduler"))()
```

## ━ APIs

### ━ assetify.scheduler.execOnLoad() (Shared)
##### @Objective: Executes specified function as soon as the library gets loaded.
```lua
local bool: result = assetify.scheduler.execOnLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduler.execOnModuleLoad() (Shared)
##### @Objective: Executes specified function as soon as the library's modules gets loaded.
```lua
local bool: result = assetify.scheduler.execOnModuleLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduler.execOnSyncLoad() (Client)
##### @Objective: Executes specified function as soon as the library's sync buffer gets loaded.
```lua
local bool: result = assetify.scheduler.execOnSyncLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduler.execScheduleOnLoad() (Shared)
##### @Objective: Schedules an execution to be fired as soon as the library gets loaded.
> ##### ⚠️ These schedules are inactive by default, you must boot them via [assetify.scheduler.boot](#-assetifyschedulerboot-shared) as per your requirements!
```lua
local bool: result = assetify.scheduler.execScheduleOnLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduler.execScheduleOnModuleLoad() (Shared)
##### @Objective: Schedules an execution to be fired as soon as the library's modules gets loaded.
> ##### ⚠️ These schedules are inactive by default, you must boot them via [assetify.scheduler.boot](#-assetifyschedulerboot-shared) as per your requirements!
```lua
local bool: result = assetify.scheduler.execScheduleOnModuleLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduler.execScheduleOnSyncLoad() (Client)
##### @Objective: Schedules an execution to be fired as soon as the library's sync buffer gets loaded.
> ##### ⚠️ These schedules are inactive by default, you must boot them via [assetify.scheduler.boot](#-assetifyschedulerboot-shared) as per your requirements!
```lua
local bool: result = assetify.scheduler.execScheduleOnSyncLoad(
  function: execFunc
)
```

---

### ━ assetify.scheduler.boot() (Shared)
##### @Objective: Boots up all scheduled executions.
```lua
local bool: result = assetify.scheduler.boot()
```