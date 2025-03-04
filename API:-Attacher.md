## » Overview
   Assetify's attachment module serves as a robust framework for managing entity attachments, enabling users to seamlessly control and customize various elements on demand.

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("attacher"))()
   ```

## » APIs

   * ## assetify.interface.createFont - *client*
      ✨ *Creates font instance.*<br>
      🚨 *This entity is automatically collected and deleted post 3 seconds of inactivity to optimize memory management. Therefore, if you wish to retain it, you will need to call it each time you intend to use it rather than relying on caching.*
      ```lua
      local font: cFont = assetify.interface.createFont(
         string: path,
         float: size
      )
      ```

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

### ━ assetify.attacher.setDetachment() (Shared)
##### @Objective: Detaches an element from attached parent.
```lua
local bool: result = assetify.attacher.setDetachment(
  element: element
)
```

### ━ assetify.attacher.clearAttachment() (Shared)
##### @Objective: Clears element's/parent's attachments.
```lua
local bool: result = assetify.attacher.clearAttachment(
  element: element
)
```