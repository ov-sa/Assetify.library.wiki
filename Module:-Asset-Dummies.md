## ━ How to create an asset's dummy?

1. Pick your desired asset based on based which the dummy should be created.
2. Pass your `dummyData` to necessary dummy APIs as per the below indicated format:
    ```lua
    local dummyData = {
        position = {x = 0, y = 0, z = 0},
        rotation = {x = 0, y = 0, z = 0},
        dimension = 0,
        interior = 0,
        syncRate = 0
    }
    assetify.createDummy(assetType, assetName, assetClump, clumpMaps, dummyData)
    ```