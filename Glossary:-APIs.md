> ### ⚠️ Disclaimer:
> **For Additional APIs, Refer our `Features` section** 👉🏻 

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
local packAssets = assetify.getAssets(
  string: assetType
)
```

---

### ━ assetify.getAsset() (Shared)
##### @Objective: Fetches valid asset's datas.
```lua
local cAsset, cData = assetify.getAsset(
  string: assetType,
  string: assetName
)
```

---

### ━ assetify.getAssetDep() (Shared)
##### @Objective: Fetches loaded asset's dependency.
```lua
local cDep = assetify.getAssetDep(
  string: assetType,
  string: assetName,
  string: depType,
  index: depIndex
)
```

---

### ━ assetify.getProgress() (Client)
##### @Objective: Retrieves library/asset's download progress.
```lua
--Syntax 1: Retrieves overall library's total progress
local cDownloaded, cBandwidth, cProgress = assetify.getProgress()

--Syntax 2: Retrieves specifically an asset's progress
local cDownloaded, cBandwidth, cProgress = assetify.getProgress(
  string: assetType,
  string: assetName
)
```

---

### ━ assetify.getAssetID() (Client)
##### @Objective: Fetches loaded asset's model ID.
```lua
local modelID = assetify.getAssetID(
  string: assetType,
  string: assetName,
  string: assetClump
)
```

---

### ━ assetify.isAssetLoaded() (Client)
##### @Objective: Fetches valid asset's load state.
```lua
local isAssetLoaded = assetify.isAssetLoaded(
  string: assetType,
  string: assetName
)
```

---

### ━ assetify.loadAsset() (Client)
##### @Objective: Loads a valid unloaded asset.
```lua
local bool = assetify.loadAsset(
  string: assetType,
  string: assetName
)
```

---

### ━ assetify.unloadAsset() (Client)
##### @Objective: Unloads a valid loaded asset.
```lua
local bool = assetify.unloadAsset(
  string: assetType,
  string: assetName
)
```

---

### ━ assetify.loadModule() (Shared)
##### @Objective: Loads modules of a valid asset.
```lua
local bool = assetify.loadModule(
  string: assetName,
  table: moduleTypes
)
```

---

### ━ assetify.loadAnim() (Client)
##### @Objective: Loads a valid animation asset on element.
```lua
local bool = assetify.loadAnim(
  element: element,
  string: assetName
)
```

---

### ━ assetify.unloadAnim() (Client)
##### @Objective: Unloads a valid animation asset from element.
```lua
local bool = assetify.unloadAnim(
  element: element,
  string: assetName
)
```

---

### ━ assetify.createShader() (Client)
##### @Objective: Creates a valid Assetify shader.
```lua
local cShader = assetify.createShader(
  element: element,
  string: shaderCategory,
  string: shaderName,
  string: textureName,
  table: shaderTextures,
  table: shaderInputs,
  table: rwCache,
  table: shaderMaps,
  string: encryptKey,
  int: shaderPriority,
  float: shaderDistance
)
```

---

### ━ assetify.clearModel() (Client)
##### @Objective: Clears model's buffer and dict.
```lua
local bool = assetify.clearModel(
  int: modelID
)
```

---

### ━ assetify.restoreModel() (Client)
##### @Objective: Restores model's buffer and dict.
```lua
local bool = assetify.restoreModel(
 int: modelID
)
```

---

### ━ assetify.playSound() (Client)
##### @Objective: Plays a valid sound asset.
```lua
local cSound = assetify.playSound(
  string: assetName,
  string: soundCategory,
  int: soundIndex,
  float: soundVolume,
  bool: isLooped
)
```

---

### ━ assetify.playSound3D() (Client)
##### @Objective: Plays a valid sound asset in 3D.
```lua
local cSound = assetify.playSound3D(
  string: assetName,
  string: soundCategory,
  int: soundIndex,
  float: soundVolume,
  float: posX,
  float: posY,
  float: posZ,
  bool: isLooped
)
```

---

### ━ assetify.setElementAsset() (Shared)
##### @Objective: Updates element's asset.
```lua
local bool = assetify.setElementAsset(
  element: element,
  string: assetType,
  string: assetName,
  string: assetClump,
  table: clumpMaps
)
```

---

### ━ assetify.getElementAssetInfo() (Shared)
##### @Objective: Retrieves element's asset details.
```lua
local assetType, assetName, assetClump, clumpMaps = assetify.getElementAssetInfo(
  element: element
)
```