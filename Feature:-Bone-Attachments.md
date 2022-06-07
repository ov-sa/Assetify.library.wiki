## ━ Valid Bones

* **Ped/Player** [🔗](https://wiki.multitheftauto.com/wiki/Bone_IDs)
    ```lua
    {1, 2, 3, 4, 5, 6, 7, 8, 21, 22, 23, 24, 25, 26, 31, 32, 33, 34, 35, 36, 41, 42, 43, 44, 51, 52, 53, 54}
    ```

## ━ Usage

1. Pick your desired element to be attached and a valid parent's bone ID to attach on.
2. Pass your `boneData` to necessary attachment APIs as per the below indicated format:
    ```lua
    local boneData = {
        id = yourParentBoneIDHere,
        position = {x = 0, y = 0, z = 0},
        rotation = {x = 0, y = 0, z = 0, isRelative = false},
        syncRate = 0
    }
    ```

## ━ APIs
  - [**assetify.setBoneAttach**](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-APIs#-assetifysetboneattach-shared) **(Shared)**
  - [**assetify.setBoneDetach**](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-APIs#-assetifysetbonedetach-shared) **(Shared)**
  - [**assetify.setBoneRefresh**](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-APIs#-assetifysetbonerefresh-shared) **(Shared)**
  - [**assetify.clearBoneAttach**](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-APIs#-assetifyclearboneattach-shared) **(Shared)**

