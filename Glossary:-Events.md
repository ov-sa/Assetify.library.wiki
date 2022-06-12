### ━ Assetify:onLoad (Shared)
##### @Objective: Fired after library gets loaded and assets are downloaded.
> ##### ⚠️ This network is destroyed instantly right after its fired, for latter usage [refer](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Scheduler#-assetifyexeconload-shared)
```lua
network:fetch("Assetify:onLoad"):on(function()
    print("Assetify successfully loaded")
end)
```

---

### ━ Assetify:onUnload (Shared)
##### @Objective: Fired after library & assets get unloaded.
```lua
network:fetch("Assetify:onUnload"):on(function()
    print("Assetify successfully unloaded")
end)
```

---

### ━ Assetify:onModuleLoad (Shared)
##### @Objective: Fired after library's modules are downloaded and loaded.
> ##### ⚠️ This network is destroyed instantly right after its fired, for latter usage [refer](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Scheduler#-assetifyexeconmoduleload-shared)
```lua
network:fetch("Assetify:onModuleLoad"):on(function()
    print("Assetify's modules successfully loaded")
end)
```

---

### ━ Assetify:onSyncLoad (Client)
##### @Objective: Fired after library's sync buffer gets loaded.
```lua
network:fetch("Assetify:onSyncLoad"):on(function()
    print("Assetify's sync buffer successfully loaded")
end)
```

---

### ━ Assetify:onLoad (Client)
##### @Objective: Fired when asset is being loaded.
```lua
network:fetch("Assetify:onLoad"):on(function(assetType, assetName)
    print("Asset Loaded: "..assetName.."("..assetType..")")
end)
```

---

### ━ Assetify:onUnload (Client)
##### @Objective: Fired when asset is being unloaded.
```lua
network:fetch("Assetify:onUnload"):on(function(assetType, assetName)
    print("Asset Unloaded: "..assetName.."("..assetType..")")
end)