### ━ onAssetifyLoad (Client)
##### @Objective: Fired after library gets loaded and asset are downloaded.
```lua
addEventHandler("onAssetifyLoad", root, function()
    print("Assetify successfully loaded")
end)
```

---

### ━ onAssetifyUnLoad (Client)
##### @Objective: Fired after library & assets get unloaded.
```lua
addEventHandler("onAssetifyUnLoad", root, function()
    print("Assetify successfully unloaded")
end)