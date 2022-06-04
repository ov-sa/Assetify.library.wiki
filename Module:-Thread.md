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