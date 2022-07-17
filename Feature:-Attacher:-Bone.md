## ━ Available Bones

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
        position = {x = 0, y = 0, z = 0}, --(Optional)
        rotation = {x = 0, y = 0, z = 0, isRelative = false}, --(Optional)
    }
    ```

## ━ APIs

### ━ assetify.attacher.setBoneAttach() (Shared)
##### @Objective: Attaches an element to a valid parent's bone.
```lua
local bool: result = assetify.attacher.setBoneAttach(
  element: element,
  element: parent,
  table: boneData
)
```

---

### ━ assetify.attacher.setBoneDetach() (Shared)
##### @Objective: Detaches an element from attached parent.
```lua
local bool: result = assetify.attacher.setBoneDetach(
  element: element
)
```

---

### ━ assetify.attacher.setBoneRefresh() (Shared)
##### @Objective: Refreshes attached element's attachment datas.
```lua
local bool: result = assetify.attacher.setBoneRefresh(
  element: element,
  table: boneData
)
```

---

### ━ assetify.attacher.clearBoneAttach() (Shared)
##### @Objective: Clears element's/parent's bone attachments.
```lua
local bool: result = assetify.attacher.clearBoneAttach(
  element: element
)
```