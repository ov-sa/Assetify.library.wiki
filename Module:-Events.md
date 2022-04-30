### ━ onAssetifyLoad (Shared)
##### @Objective: Fired after library gets loaded and asset are downloaded.
```lua
addEventHandler("onAssetifyLoad", root, function()
    print("Assetify successfully loaded")
end)
```

---

### ━ onAssetifyUnLoad (Shared)
##### @Objective: Fired after library & assets get unloaded.
```lua
addEventHandler("onAssetifyUnLoad", root, function()
    print("Assetify successfully unloaded")
end)
```

---

### ━ onAssetifyModuleLoad (Client)
##### @Objective: Fired after library's modules are downloaded and loaded.
```lua
addEventHandler("onAssetifyModuleLoad ", root, function()
    print("Assetify's modules successfully loaded")
end)
```

---

### ━ onAssetLoad (Client)
##### @Objective: Fired when asset is loaded.
```lua
addEventHandler("onAssetLoad", root, function(assetType, assetName)
    print("Asset Loaded: "..assetName.."("..assetType..")")
end)
```

---

### ━ onAssetUnLoad (Client)
##### @Objective: Fired when asset is unloaded.
```lua
addEventHandler("onAssetUnLoad", root, function(assetType, assetName)
    print("Asset Unloaded: "..assetName.."("..assetType..")")
end)