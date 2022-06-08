## ━ APIs

---

### ━ assetify.renderer.isVirtualRendering() (Client)
##### @Objective: Retrieves virtual rendering's state.
```lua
local bool = assetify.renderer.isVirtualRendering()
```

---

### ━ assetify.renderer.setVirtualRendering() (Client)
##### @Objective: Sets virtual rendering's state.
```lua
local bool = assetify.renderer.setVirtualRendering(state, rtModes)
```

---

### ━ assetify.renderer.getVirtualSource() (Client)
##### @Objective: Fetches virtual source.
```lua
local cSource = assetify.renderer.getVirtualSource()
```

---

### ━ assetify.renderer.getVirtualRTs() (Client)
##### @Objective: Fetches virtual RTs.
```lua
local cSource = assetify.renderer.getVirtualRTs()
```

---

### ━ assetify.renderer.setTimeSync() (Client)
##### @Objective: Sets time-sync's state.
```lua
local bool = assetify.renderer.setTimeSync(state)
```

---

### ━ assetify.renderer.setServerTick() (Client)
##### @Objective: Syncs server's tick.
```lua
local bool = assetify.renderer.setServerTick(serverTick)
```

---

### ━ assetify.renderer.setMinuteDuration() (Client)
##### @Objective: Syncs minute duration (Milliseconds in a minute).
```lua
local bool = assetify.renderer.setMinuteDuration(minuteDuration)
```
