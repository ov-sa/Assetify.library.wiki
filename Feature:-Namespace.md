## ━ What's the Objective?

Namespaces are useful when you've to control the scope of the variables & handlers. Beside that they are also widely used to organize code into logical groups and to prevent name collisions that can occur especially when you are dealing w/ multiple scripts that utilizes same naming.
This module additionally also features a lightweight way to simulate class & their instances while having public & private members fully supported out of the box!

`Namespace` & `Class` supports public & private member variables & functions. Private members are completely protected from being accessed via global scope unless the user **"INTENTIONALLY"** exposes it. 

> **Fun Fact: Moreover `Class` can be namespaced as well, i.e you can create classes inside namespace without conflicting the global or other classes declared within some other namespace!**

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import())()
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