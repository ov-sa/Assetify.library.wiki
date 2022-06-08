## ━ APIs

### ━ assetify.renderer.isVirtualRendering() (Client)
##### @Objective: Retrieves virtual rendering's state.
```lua
local bool: result = assetify.renderer.isVirtualRendering()
```

---

### ━ assetify.renderer.setVirtualRendering() (Client)
##### @Objective: Sets virtual rendering's state.
```lua
local bool: result = assetify.renderer.setVirtualRendering(
  bool: state,
  table: rtModes
)
```

---

### ━ assetify.renderer.getVirtualSource() (Client)
##### @Objective: Fetches virtual source.
```lua
local element/bool: cSource = assetify.renderer.getVirtualSource()
```

---

### ━ assetify.renderer.getVirtualRTs() (Client)
##### @Objective: Fetches virtual RTs.
```lua
local table/bool: cVRTs = assetify.renderer.getVirtualRTs()
```

---

### ━ assetify.renderer.setTimeSync() (Client)
##### @Objective: Sets time-sync's state.
```lua
local bool: result = assetify.renderer.setTimeSync(
  bool: state
)
```

---

### ━ assetify.renderer.setServerTick() (Client)
##### @Objective: Syncs server's tick.
```lua
local bool: result = assetify.renderer.setServerTick(
  float: tick
)
```

---

### ━ assetify.renderer.setMinuteDuration() (Client)
##### @Objective: Syncs minute duration (Milliseconds in a minute).
```lua
local bool: result = assetify.renderer.setMinuteDuration(
  float: duration
)
```
