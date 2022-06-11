## ━ What's the Objective?

Creating plenty of custom events creates unknowingly alot of issues on performance side. Moreover even the `exports` provided by MTA is slower inclusive of `call` which outperforms `exports` but isn't asper our taste. With our networking solution, you can ditch default events and exports & use await/callbacks lllrly as on FiveM. Beyond that we had to do this primarily for our vEngine's network implementation.

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("networker"))()
```

## ━ APIs

### ━ network:create() (Shared)
##### @Objective: Creates a new network.
```lua
local network: cNetwork = network:create(
  string: name,
  bool: isCallback
)
```

---

### ━ network:destroy() (Shared)
##### @Objective: Destroys an existing network.
```lua
local bool: result = self:destroy()
```

---

### ━ network:fetch() (Shared)
##### @Objective: Fetches network from name.
```lua
local network: cNetwork = network:fetch(
  string: name,
  bool: isRemote
)
```

---

### ━ network:on() (Shared)
##### @Objective: Subscribes a handler on a valid network.
```lua
--Note #1: Non callback networks can have multiple handlers while callback supports only 1 handler
--Note #2: When Async handling is enabled, first parameter is always a thread instance 
local bool: result = self:on(
  function: exec,
  bool: isAsync
)
```

---

### ━ network:off() (Shared)
##### @Objective: Unsubscribes a subscribed handler from the network.
```lua
local bool: result = self:off(
  function: exec
)
```

---

### ━ network:emit() (Shared)
##### @Objective: Emits to a network.
```lua
--Syntax #1:

--#Local
local bool: result = network:emit(
  string: name,
  bool: isRemote,
  ...
)

--#Client -> Server
local bool: result = network:emit(
  string: name,
  bool: isRemote,
  bool: isLatent,
  ...
)

--#Server -> Client
local bool: result = network:emit(
  string: name,
  bool: isRemote,
  bool: isLatent,
  player: isReceiver,
  ...
)


--Syntax #2 (Local Only):
local bool: result = self:emit(...)
```

---

### ━ network:emitCallback() (Shared)
##### @Objective: Emits to a network and awaits for its result.
```lua
--Syntax #1:

--Local
local bool: result = network:emitCallback(
  thread: cThread,
  string: name,
  bool: isRemote,
  ...
)

--#Client -> Server
local bool: result = network:emitCallback(
  thread: cThread,
  string: name,
  bool: isRemote,
  bool: isLatent,
  ...
)

--#Server -> Client
local bool: result = network:emitCallback(
  thread: cThread,
  string: name,
  bool: isRemote,
  bool: isLatent,
  player: isReceiver,
  ...
)


--Syntax #2 (Local Only):
local bool: result = self:emit(
  thread: cThread,
  ...
)
```