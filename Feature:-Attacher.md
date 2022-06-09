## ━ What's the Objective?

None of public 3rd party bone-attachment resources meets/suits our criteria of optimization; We've carefully implemented our port with dynamically controllable sync rate to avoid overusing CPU %. Moreover, Its integrated w/ our custom streamer to boost performance which none of those public ones provide 🤷‍♀️

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("attacher"))()
```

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
        syncRate = 0 --(Optional) Higher the sync rate, better the FPS (Use it wisely for example dynamically controlling depending distance of remote players from client)
    }
    ```

## ━ APIs

### ━ assetify.setBoneAttach() (Shared)
##### @Objective: Attaches an element to a valid parent's bone.
```lua
local bool: result = assetify.attacher.setBoneAttach(
  element: element,
  element: parent,
  table: boneData
)
```

---

### ━ assetify.setBoneDetach() (Shared)
##### @Objective: Detaches an element from attached parent.
```lua
local bool: result = assetify.attacher.setBoneDetach(
  element: element
)
```

---

### ━ assetify.setBoneRefresh() (Shared)
##### @Objective: Refreshes attached element's attachment datas.
```lua
local bool: result = assetify.attacher.setBoneRefresh(
  element: element,
  table: boneData
)
```

---

### ━ assetify.clearBoneAttach() (Shared)
##### @Objective: Clears element's/parent's bone attachments.
```lua
local bool: result = assetify.attacher.clearBoneAttach(
  element: element
)
```