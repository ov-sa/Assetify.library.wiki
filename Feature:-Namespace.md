## ━ What's the Objective?

Namespaces are useful when you've to control or limit the scope of the variables & handlers. Beside that they are also widely used to organize code into logical groups and to prevent naming collisions that can occur especially when you are dealing w/ multiple scripts that utilizes same naming.
This module additionally also features a lightweight way to simulate classes & their instances while having public & private members fully supported out of the box!

`Namespace` & `Class` both does support public & private member variables & functions. Private members are completely protected from being accessed via global scope unless the user **"INTENTIONALLY"** exposes it. Moreover `Class` can be namespaced as well; **i.e** you can create classes inside namespace without conflicting the global or other namespaced classes while using same namings!

## ━ How to Import?

It gets imported automatically by default whenever you initialize `assetify`.

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import())()
```

## ━ APIs

### ━ namespace:create() (Shared)
##### @Objective: Creates the specified namespace.
> ##### ⚠️ Always ensure to localize the namespace instance to avoid being exposed to global scope.
```lua
--Note: Public & Private members can be appended later via cNamespace.public & cNamespace.private respectively.
local namespace: cNamespace = namespace:create(
  string: type --Name of your namespace
)
```

---

### ━ namespace:destroy() (Shared)
##### @Objective: Destroys an existing namespace.
> ##### ⚠️ Destroying namespace also destroys any further classes located within it.
```lua
local bool: result = namespace:delete(
  string: type --Name of your namespace
)
```

---

### ━ class:create() (Shared)
##### @Objective: Creates the specified class.
> ##### ⚠️ Always ensure to localize the class instance to avoid being exposed to global scope.
```lua
--Note: Public & Private members can be appended later via cNamespace.public & cNamespace.private respectively.
local namespace: cNamespace = namespace:create(
  string: type, --Name of your class
  table: parent, --(Optional) Any table that you wish utilize for creating the class. Parent must not be classes inorder to get created if specified.
  string: namespace --(Optional) Namespace of the class that you want to limit the access within. Prior to specifying namespace's existence must be ensured.
)
```