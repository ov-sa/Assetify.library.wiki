## ━ How to Import Module?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:fetchNetworker())()
```

---

### ━ network:create() (Shared)
##### @Objective: Creates a new network.
```lua
local cNetwork = network:create(name, isCallback)
```

---

### ━ network:destroy() (Shared)
##### @Objective: Destroys an existing network.
```lua
local bool = self:destroy()
```

---

### ━ network:fetch() (Shared)
##### @Objective: Fetches network from name.
```lua
local cNetwork = network:fetch(name)
```

---

### ━ network:on() (Shared)
##### @Objective: Subscribes a handler on a valid network.
```lua
--Note: Non callback networks can have multiple handlers while callback supports only 1 handler
local bool = self:on(exec)
```

---

### ━ network:off() (Shared)
##### @Objective: Unsubscribes a subscribed handler from the network.
```lua
local bool = self:off(exec)
```

---

### ━ network:emit() (Shared)
##### @Objective: Emits to a network.
```lua
--Syntax #1:
local bool = network:emit(name, isRemote, args...)

--Syntax #2:
local bool = self:emit(args...)
```

---

### ━ network:emitCallback() (Shared)
##### @Objective: Emits to a network.
```lua
--Syntax #1:
local bool = network:emitCallback(cThread, name, isRemote, args...)

--Syntax #2:
local bool = self:emit(cThread, args...)
```