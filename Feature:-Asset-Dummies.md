## ━ What's the Objective?

Dummies are used to create static clones of pre-existing assets, which could be useful especially for the purpose of custom mapping. Dummies are integrated w/ custom streamer to provide better FPS.

## ━ Usage

1. Pick your desired asset based on based which the dummy should be created.
2. Pass your `dummyData` to necessary dummy APIs as per the below indicated format:
    ```lua
    local dummyData = {
        position = {x = 0, y = 0, z = 0}, --(Optional)
        rotation = {x = 0, y = 0, z = 0}, --(Optional)
        dimension = 0, --(Optional)
        interior = 0, --(Optional)
        syncRate = 0 --(Optional) Higher the sync rate, better the FPS (Use it wisely for example dynamically controlling depending on the distance of remote players from client)
    }
    ```

## ━ APIs

### ━ assetify.createDummy() (Shared)
##### @Objective: Creates a dummy of a valid asset.
```lua
local element: cDummy = assetify.createDummy(
  string: assetType,
  string: assetName,
  string: assetClump,
  table: clumpMaps,
  table: dummyData
)
```