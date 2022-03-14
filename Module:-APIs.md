### ━ assetify.isLoaded()
##### @Objective: Verifies whether the library is loaded and assets are downloaded.
```lua
local isAssetifyLoaded = assetify.isLoaded()
```

---

### ━ assetify.getID()
##### @Objective: Fetches loaded asset's model ID.
```lua
local modelID = assetify.getID(assetType, assetName, assetClump)
```

---

### ━ assetify.isAssetLoaded()
##### @Objective: Fetches valid asset's load state.
```lua
local isAssetLoaded = assetify.isAssetLoaded(assetType, assetName)
```

---

### ━ assetify.loadAsset()
##### @Objective: Loads a valid unloaded asset.
```lua
local bool = assetify.loadAsset(assetType, assetName)
```

---

### ━ assetify.unloadAsset()
##### @Objective: Unloads a valid loaded asset.
```lua
local bool = assetify.unloadAsset(assetType, assetName)
```

---

### ━ assetify.setBoneAttach()
##### @Objective: Attaches a element to a valid parent's bone.
```lua
local bool = assetify.setBoneAttach(element, parent, boneData)
```

---

### ━ assetify.setBoneDetach(element)
##### @Objective: Attaches a element to a valid parent's bone.
```lua
local bool = assetify.setBoneDetach(element)
```

---

### ━ assetify.setCharacter()
##### @Objective: Updates ped/player's element model.
```lua
local bool = assetify.setCharacter(element, assetName, assetClump, clumpMaps)
```

---

### ━ assetify.setVehicle()
##### @Objective: Updates vehicle's element model.
```lua
local bool = assetify.setVehicle(element, assetName, assetClump, clumpMaps)
```