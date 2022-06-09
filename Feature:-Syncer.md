## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("syncer"))()
```

## ━ APIs
> ### ⚠️ Disclaimer:
> **Client-Side setters aren't auto synced to server**

### ━ assetify.setGlobalData() (Shared)
##### @Objective: Sets a global data's value.
```lua
local bool: result = assetify.setGlobalData(
  string: data,
  ~: value
)
```

---

### ━ assetify.getGlobalData() (Shared)
##### @Objective: Retrieves specified global data's value.
```lua
local bool: result = assetify.getGlobalData(
  string: data
)
```

---

### ━ assetify.setEntityData() (Shared)
##### @Objective: Sets a element's data's value.
```lua
local bool: result = assetify.setEntityData(
  element: element,
  string: data,
  ~: value
)
```

---

### ━ assetify.getEntityData() (Shared)
##### @Objective: Retrieves specified element's data's value.
```lua
local bool: result = assetify.getEntityData(
  element: element,
  string: data
)
```