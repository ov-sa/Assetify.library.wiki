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