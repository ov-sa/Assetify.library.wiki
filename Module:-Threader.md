## ━ What's the Objective?

Most importantly for `Async` operation when you've plenty of executions to be performed on some heavy data which would cause infinite loop termination normally. Essentially its also needed by Async/Await functionality provided by the same module.

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("threader"))()
```

## ━ APIs

### ━ assetify.thread:isInstance() (Shared)
##### @Objective: Verifies whether the entity is a thread.
```lua
--Syntax #1:
local bool: result = assetify.thread:isInstance(
  thread: self
)

--Syntax #2:
local bool: result = self:isInstance()
```

---

### ━ assetify.thread:create() (Shared)
##### @Objective: Creates a new thread.
```lua
--Syntax #1:
local thread: cThread = assetify.thread:create(
  function: exec
)

--Syntax #2:
local thread: cThread = async(
  function: exec
)
```

---

### ━ assetify.thread:createHeartbeat() (Shared)
##### @Objective: Creates a new heartbeat.
```lua
local thread: cThread = assetify.thread:createHeartbeat(
  function: conditionExec,
  function: exec,
  int = rate
)
```

---

### ━ assetify.thread:destroy() (Shared)
##### @Objective: Destroys an existing thread.
```lua
local bool: result = self:destroy()
```

---

### ━ assetify.thread:pause() (Shared)
##### @Objective: Pauses the current thread.
```lua
local bool: result = assetify.thread:pause()
```

---

### ━ assetify.thread:status() (Shared)
##### @Objective: Retrieves the status of a specified thread.
```lua
local string: status = self:status()
```

---

### ━ assetify.thread:resume() (Shared)
##### @Objective: Resumes a paused thread.
```lua
--Syntax #1:
local bool: result = self:resume()

--Syntax #2:
--Note: Use this when you need to repeatedly resume a thread
local bool: result = self:resume({
    executions = 1 --Number of executions within a resume
    frames = 100 --Number of frames to run the resume interval at
})
```

---

### ━ assetify.thread:sleep() (Shared)
##### @Objective: Pauses the current for specified duration.
```lua
--Duration must in milliseconds
local bool: result = self:sleep(
  int: duration
)
```

---

### ━ assetify.thread:await() (Shared)
##### @Objective: Pauses the current thread & awaits the exec to be resolved.
```lua
local bool: result = self:await(
  function: exec
)
```

---

### ━ assetify.thread:resolve() (Shared)
##### @Objective: Explicitly resolves an awaiting thread.
```lua
local bool: result = self:resolve(...)
```