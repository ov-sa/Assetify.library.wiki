## ━ What's the Objective?

Quaternions are simplified representation of complex
numbers on 4 dimensions (1 real & 3 imaginary dimensions). Quats widely known for representing rotations precisely have special desirable properties compared to other form of representation such as 'Euler', 'Matrix' where you would end up with bottleneck due to Gimbal locks. Beside rotations quats are also pretty useful for generic math. 

If you still have no idea how useful they are or where to apply/utilize them in the right way, then make sure to read: https://math.dartmouth.edu/~jvoight/quat-book.pdf

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("namespacer"))()
```

## ━ APIs

### ━ assetify.namespace:create() (Shared)
##### @Objective: Creates the specified namespace.
> ##### ⚠️ Always ensure to localize the namespace instance to avoid being exposed to global scope.
```lua
--Note: Public & Private members can be appended later via cNamespace.public & cNamespace.private respectively.
local assetify.namespace: cNamespace = assetify.namespace:create(
  string: type --Name of your namespace,
  table: parent --(Optional) Any non class table that you wish to utilize for creating the namespace.
)
```

---

### ━ assetify.namespace:destroy() (Shared)
##### @Objective: Destroys an existing namespace.
> ##### ⚠️ Destroying namespace will also destroy any further classes & their instances located within it.
```lua
local bool: result = assetify.namespace:destroy(
  string: type --Name of your namespace
)
```

---

### ━ assetify.class:getType() (Shared)
##### @Objective: Retrieves class's type.
```lua
local string: type = self:getType()
```

---


### ━ assetify.class:create() (Shared)
##### @Objective: Creates the specified class.
> ##### ⚠️ Always ensure to localize the class instance to avoid being exposed to global scope.
```lua
--Note: Public & Private members can be appended later via cClass.public & cClass.private respectively.
local assetify.class: cClass = assetify.class:create(
  string: type, --Name of your class
  table: parent, --(Optional) Any non class table that you wish to utilize for creating the class.
  string: namespace --(Optional) Valid namespace that you prefer to scope the class within. If not specified the instance will be created within the global scope.
)
```

---

### ━ assetify.class:destroy() (Shared)
##### @Objective: Destroys the specified class.
> ##### ⚠️ Destroying class also destroys all of its belonging instances.
```lua
local bool: result = assetify.class:destroy(
  assetify.class: instance
)
```

---

### ━ assetify.class:isInstance() (Shared)
##### @Objective: Verifies whether the table is an instance of the specified class.
```lua
local bool: result = self:isInstance(cInstance)
```

---

### ━ assetify.class:createInstance() (Shared)
##### @Objective: Creates an instance of the specified class.
```lua
local class <instance>: cInstance = self:createInstance()
```

---

### ━ assetify.class:destroyInstance() (Shared)
##### @Objective: Destroys specified instance.
```lua
local bool: result = cInstance:destroyInstance()
```