## ━ What's the Objective?

Namespaces are useful when you've to control the scope of the variables & handlers. Beside that they are also widely used to organize code into logical groups and to prevent name collisions that can occur especially when you are dealing w/ multiple scripts that utilizes same naming.
This module additionally also features a lightweight way to simulate class & their instances while having public & private members fully supported out of the box!

`Namespace` & `Class` supports public & private member variables & functions. Private members are completely protected from being accessed via global scope unless the user **"INTENTIONALLY"** exposes it. `Class` can be namespaced as well; i.e you can create classes inside namespace without conflicting the global or other namespaced classes while using same namings!

## ━ How to Import?

It gets imported automatically by default whenever you initialize `assetify`.

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import())()
```

## ━ APIs

### ━ namespace:create() (Shared)
##### @Objective: Creates the specified namespace.
> **⚠️ Always ensure to localize the namespace instance to avoid being exposing to global scope.**
```lua
local namespace: cNamespace = namespace:create(
  string: type --Name of your namespace
)
--Public & Private members can be appended to namespace.public & namespace.private repsectively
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