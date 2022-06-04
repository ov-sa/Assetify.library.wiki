---

### ━ thread:create(exec) (Shared)
##### @Objective: Creates a new thread.
```lua
local cThread = thread:create(exec)
```

---

### ━ thread:destroy() (Shared)
##### @Objective: Destroys an existing thread.
```lua
local bool = cThread:destroy()
```

---

### ━ thread:pause() (Shared)
##### @Objective: Pauses the current thread.
```lua
local bool = thread:pause()
```

---

### ━ thread:resume() (Shared)
##### @Objective: Resumes a paused thread.
```lua
--Syntax: 1
local bool = cThread:resume()

--Syntax: 2
local bool = cThread:resume({

})
```

---

### ━ thread:sleep() (Shared)
##### @Objective: Pauses the current for specified duration.
```lua
--Duration must in milliseconds
local bool = cThread:sleep(duration)
```

---

### ━ thread:await() (Shared)
##### @Objective: Pauses the current thread & awaits the exec to be resolved.
```lua
local bool = cThread:await(exec)
```

---

### ━ thread:resolve() (Shared)
##### @Objective: Explicitly resolves an awaiting thread.
```lua
local bool = cThread:resolve(...)
```