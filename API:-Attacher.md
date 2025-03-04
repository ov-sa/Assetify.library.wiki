## » Overview
   Assetify provides a suite of API functionalities designed to include customizable input and scroll events, allowing users to seamlessly integrate these features into their external resources without the need for manual scripting. Additionally, the Interface module incorporates intelligent memory management such as automatically collect unused fonts/textures etc to free them after a designated idle period, thereby enhancing memory efficiency and ensuring a streamlined performance.

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("interface"))()
   ```

## » APIs

### ━ assetify.attacher.setAttachment() (Shared)
##### @Objective: Attaches an element to a valid parent's bone.
```lua
local bool: result = assetify.attacher.setAttachment(
  element: element,
  element: parent,
  float: offX, --(Optional) By default it uses '0' as fallback
  float: offY, --(Optional) By default it uses '0' as fallback
  float: offZ, --(Optional) By default it uses '0' as fallback
  float: rotX, --(Optional) By default it uses '0' as fallback
  float: rotY, --(Optional) By default it uses '0' as fallback
  float: rotZ --(Optional) By default it uses '0' as fallback
)
```

---

### ━ assetify.attacher.setDetachment() (Shared)
##### @Objective: Detaches an element from attached parent.
```lua
local bool: result = assetify.attacher.setDetachment(
  element: element
)
```

---

### ━ assetify.attacher.clearAttachment() (Shared)
##### @Objective: Clears element's/parent's attachments.
```lua
local bool: result = assetify.attacher.clearAttachment(
  element: element
)
```