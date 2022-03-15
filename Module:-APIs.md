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
##### @Objective: Attaches an element to a valid parent's bone.
```lua
local bool = assetify.setBoneAttach(element, parent, boneData)
```

---

### ━ assetify.setBoneDetach()
##### @Objective: Detaches an element from attached parent.
```lua
local bool = assetify.setBoneDetach(element)
```

---

### ━ assetify.setBoneRefresh()
##### @Objective: Refreshes attached element's attachment datas.
```lua
local bool = assetify.setBoneRefresh(element, boneData)
```

---

### ━ assetify.clearBoneAttach()
##### @Objective: Clears element's/parent's bone attachments.
```lua
local bool = assetify.clearBoneAttach(element)
```

---

### ━ assetify.setElementAsset()
##### @Objective: Updates element's asset model.
```lua
local bool = assetify.setElementAsset(element, assetName, assetClump, clumpMaps)
```