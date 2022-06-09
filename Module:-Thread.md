## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("threader"))()
```

## ━ APIs

### ━ thread:isInstance() (Shared)
##### @Objective: Verifies whether the entity is a thread.
```lua
--Syntax #1:
local bool = thread:isInstance(
  thread: self
)

--Syntax #2:
local bool = self:isInstance()
```

---

### ━ thread:create() (Shared)
##### @Objective: Creates a new thread.
```lua
--Syntax #1:
local cThread = thread:create(
  function: exec
)

--Syntax #2:
local cThread = async(
  function: exec
)
```

---

### ━ thread:destroy() (Shared)
##### @Objective: Destroys an existing thread.
```lua
local bool = self:destroy()
```

---

### ━ thread:pause() (Shared)
##### @Objective: Pauses the current thread.
```lua
local bool = thread:pause()
```

---

### ━ thread:status() (Shared)
##### @Objective: Retrieves the status of a specified thread.
```lua
local status = self:status()
```

---

### ━ thread:resume() (Shared)
##### @Objective: Resumes a paused thread.
```lua
--Syntax #1:
local bool = self:resume()

--Syntax #2:
--Note: Use this when you need to repeatedly resume a thread
local bool = self:resume({
    executions = 1 --Number of executions within a resume
    frames = 100 --Number of frames to run the resume interval at
})
```

---

### ━ thread:sleep() (Shared)
##### @Objective: Pauses the current for specified duration.
```lua
--Duration must in milliseconds
local bool = self:sleep(
  int: duration
)
```

---

### ━ thread:await() (Shared)
##### @Objective: Pauses the current thread & awaits the exec to be resolved.
```lua
local bool = self:await(
  function: exec
)
```

---

### ━ thread:resolve() (Shared)
##### @Objective: Explicitly resolves an awaiting thread.
```lua
local bool = self:resolve(...)
```