### ━ Assetify:onLoad (Shared)
##### @Objective: Fired after library gets loaded and assets are downloaded.
> ##### ⚠️ This network is destroyed instantly right after its fired, for latter usage [refer](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Scheduler#-assetifyexeconload-shared)
```lua
assetify.network:fetch("Assetify:onLoad", true):on(function()
    print("Assetify successfully loaded")
end)
```

---

### ━ Assetify:onUnload (Shared)
##### @Objective: Fired after library & assets get unloaded.
```lua
assetify.network:fetch("Assetify:onUnload", true):on(function()
    print("Assetify successfully unloaded")
end)
```

---

### ━ Assetify:onModuleLoad (Shared)
##### @Objective: Fired after library's modules are downloaded and loaded.
> ##### ⚠️ This network is destroyed instantly right after its fired, for latter usage [refer](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Scheduler#-assetifyexeconmoduleload-shared)
```lua
assetify.network:fetch("Assetify:onModuleLoad", true):on(function()
    print("Assetify's modules successfully loaded")
end)
```

---

### ━ Assetify:onResourceLoad (Shared)
##### @Objective: Fired after hooked resource's loaded.
```lua
assetify.network:fetch("Assetify:onResourceLoad", true):on(function(resourceName, resourceSource)
    print("Resource: "..resourceName.." successfully loaded")
end)
```

---

### ━ Assetify:onResourceFlush (Shared)
##### @Objective: Fired after hooked resource's flushed.
```lua
assetify.network:fetch("Assetify:onResourceFlush", true):on(function(resourceName, resourceSource)
    print("Resource: "..resourceName.." successfully flushed")
end)
```

---

### ━ Assetify:onResourceUnload (Shared)
##### @Objective: Fired after hooked resource's unloaded.
```lua
assetify.network:fetch("Assetify:onResourceUnload ", true):on(function(resourceName, resourceSource)
    print("Resource: "..resourceName.." successfully unloaded")
end)
```

---

### ━ Assetify:onAssetLoad (Client)
##### @Objective: Fired when asset is being loaded.
```lua
assetify.network:fetch("Assetify:onAssetLoad", true):on(function(assetType, assetName)
    print("Asset Loaded: "..assetName.."("..assetType..")")
end)
```

---

### ━ Assetify:onAssetUnload (Client)
##### @Objective: Fired when asset is being unloaded.
```lua
assetify.network:fetch("Assetify:onAssetUnload", true):on(function(assetType, assetName)
    print("Asset Unloaded: "..assetName.."("..assetType..")")
end)
```

---

### ━ Assetify:onGlobalDataChange (Shared)
##### @Objective: Fired when global data changes.
```lua
assetify.network:fetch("Assetify:onGlobalDataChange", true):on(function(data, oldValue, newValue)
    print("Global Data Changed: "..data.." : "..tostring(oldValue).." : "..tostring(newValue))
end)
```

---

### ━ Assetify:onEntityDataChange (Shared)
##### @Objective: Fired when entity data changes.
```lua
assetify.network:fetch("Assetify:onEntityDataChange", true):on(function(element, data, oldValue, newValue)
    print("Entity Data Changed: "..tostring(element).." : "..data.." : "..tostring(oldValue).." : "..tostring(newValue))
end)
```