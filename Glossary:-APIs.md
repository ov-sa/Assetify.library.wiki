---

### ━ assetify.isLoaded() (Shared)
##### @Objective: Verifies whether the library is loaded and assets are downloaded.
```lua
local isAssetifyLoaded = assetify.isLoaded()
```

---

### ━ assetify.isModuleLoaded() (Shared)
##### @Objective: Verifies whether the library's modules are downloaded and loaded.
```lua
local isModuleLoaded = assetify.isModuleLoaded()
```

---

### ━ assetify.getAssets() (Shared)
##### @Objective: Fetches list of valid assets within a pack.
```lua
local packAssets = assetify.getAssets(assetType)
```

---

### ━ assetify.getAsset() (Shared)
##### @Objective: Fetches valid asset's datas.
```lua
local cAsset, cData = assetify.getAsset(assetType, assetName)
```

---

### ━ assetify.getAssetDep() (Shared)
##### @Objective: Fetches loaded asset's dependency.
```lua
local cDep = assetify.getAssetDep(assetType, assetName, depType, depIndex)
```

---

### ━ assetify.execOnLoad() (Shared)
##### @Objective: Executes specified function as soon as the library gets loaded.
```lua
local bool = assetify.execOnLoad(execFunc)
```

---

### ━ assetify.execOnModuleLoad() (Shared)
##### @Objective: Executes specified function as soon as the library's modules gets loaded.
```lua
local bool = assetify.execOnModuleLoad(execFunc)
```

---

### ━ assetify.scheduleExec.execOnLoad() (Shared)
##### @Objective: Schedules an execution to be fired as soon as the library gets loaded.
```lua
local bool = assetify.scheduleExec.execOnLoad(execFunc)
```

---

### ━ assetify.scheduleExec.execOnModuleLoad() (Shared)
##### @Objective: Schedules an execution to be fired as soon as the library's modules gets loaded.
```lua
local bool = assetify.scheduleExec.execOnModuleLoad(execFunc)
```

---

### ━ assetify.scheduleExec.boot() (Shared)
##### @Objective: Boots up all scheduled executions.
```lua
local bool = assetify.scheduleExec.boot()
```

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

---

### ━ assetify.light.planar.create() (Client)
##### @Objective: Creates a planar light.
```lua
local cLight = assetify.light.planar.create(lightType, lightData, shaderInputs, isScoped, isDefaultStreamer)
```

---

### ━ assetify.light.planar.setResolution() (Client)
##### @Objective: Sets planar light's resolution.
```lua
local bool = assetify.light.planar.setResolution(cLight, resolution)
```

---

### ━ assetify.light.planar.setTexture() (Client)
##### @Objective: Sets planar light's texture.
```lua
local bool = assetify.light.planar.setTexture(cLight, texture)
```

---

### ━ assetify.light.planar.setColor() (Client)
##### @Objective: Sets planar light's color.
```lua
local bool = assetify.light.planar.setColor(cLight, r, g, b, a)
```

---

### ━ assetify.getProgress() (Client)
##### @Objective: Retrieves library/asset's download progress.
```lua
--Syntax 1: Retrieves overall library's total progress
local cDownloaded, cBandwidth, cProgress = assetify.getProgress()

--Syntax 2: Retrieves specifically an asset's progress
local cDownloaded, cBandwidth, cProgress = assetify.getProgress(assetType, assetName)
```

---

### ━ assetify.getAssetID() (Client)
##### @Objective: Fetches loaded asset's model ID.
```lua
local modelID = assetify.getAssetID(assetType, assetName, assetClump)
```

---

### ━ assetify.isAssetLoaded() (Client)
##### @Objective: Fetches valid asset's load state.
```lua
local isAssetLoaded = assetify.isAssetLoaded(assetType, assetName)
```

---

### ━ assetify.loadAsset() (Client)
##### @Objective: Loads a valid unloaded asset.
```lua
local bool = assetify.loadAsset(assetType, assetName)
```

---

### ━ assetify.unloadAsset() (Client)
##### @Objective: Unloads a valid loaded asset.
```lua
local bool = assetify.unloadAsset(assetType, assetName)
```

---

### ━ assetify.loadModule() (Shared)
##### @Objective: Loads modules of a valid asset.
```lua
local bool = assetify.loadModule(assetName, moduleTypes)
```

---

### ━ assetify.loadAnim() (Client)
##### @Objective: Loads a valid animation asset on element.
```lua
local bool = assetify.loadAnim(element, assetName)
```

---

### ━ assetify.unloadAnim() (Client)
##### @Objective: Unloads a valid animation asset from element.
```lua
local bool = assetify.unloadAnim(element, assetName)
```

---

### ━ assetify.createShader() (Client)
##### @Objective: Creates a valid Assetify shader.
```lua
local cShader = assetify.createShader(element, shaderCategory, shaderName, textureName, shaderTextures, shaderInputs, rwCache, shaderMaps, encryptKey, shaderPriority, shaderDistance)
```

---

### ━ assetify.clearModel() (Client)
##### @Objective: Clears model's buffer and dict.
```lua
local bool = assetify.clearModel(modelID)
```

---

### ━ assetify.restoreModel() (Client)
##### @Objective: Restores model's buffer and dict.
```lua
local bool = assetify.restoreModel(modelID)
```

---

### ━ assetify.playSound() (Client)
##### @Objective: Plays a valid sound asset.
```lua
local cSound = assetify.playSound(assetName, soundCategory, soundIndex, soundVolume, isLooped)
```

---

### ━ assetify.playSound3D() (Client)
##### @Objective: Plays a valid sound asset in 3D.
```lua
local cSound = assetify.playSound3D(assetName, soundCategory, soundIndex, soundVolume, posX, posY, posZ, isLooped)
```

---

### ━ assetify.createDummy() (Client) [🔗](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Asset-Dummies)
##### @Objective: Creates a dummy of a valid asset.
```lua
local cDummy = assetify.createDummy(assetType, assetName, assetClump, clumpMaps, dummyData)
```

---

### ━ assetify.setElementAsset() (Shared)
##### @Objective: Updates element's asset.
```lua
local bool = assetify.setElementAsset(element, assetType, assetName, assetClump, clumpMaps)
```

---

### ━ assetify.getElementAssetInfo() (Shared)
##### @Objective: Retrieves element's asset details.
```lua
local assetType, assetName, assetClump, clumpMaps = assetify.getElementAssetInfo(element)
```

---

### ━ assetify.setBoneAttach() (Shared) [🔗](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Bone-Attachments)
##### @Objective: Attaches an element to a valid parent's bone.
```lua
local bool = assetify.setBoneAttach(element, parent, boneData)
```

---

### ━ assetify.setBoneDetach() (Shared) [🔗](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Bone-Attachments)
##### @Objective: Detaches an element from attached parent.
```lua
local bool = assetify.setBoneDetach(element)
```

---

### ━ assetify.setBoneRefresh() (Shared) [🔗](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Bone-Attachments)
##### @Objective: Refreshes attached element's attachment datas.
```lua
local bool = assetify.setBoneRefresh(element, boneData)
```

---

### ━ assetify.clearBoneAttach() (Shared) [🔗](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Bone-Attachments)
##### @Objective: Clears element's/parent's bone attachments.
```lua
local bool = assetify.clearBoneAttach(element)
```