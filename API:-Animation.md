## » Overview
   todo.

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("animation"))()
   ```

## » APIs

   * ## assetify.animation.load - *client*
      ✨*Loads a valid animation asset on element.*
      ```lua
      local bool: result = assetify.animation.load(
         element: element,
         string: assetName
      )
      ```

   * ## assetify.animation.unload - *client*
      ✨*Unloads a valid animation asset from element.*
      ```lua
      local bool: result = assetify.animation.unload(
         element: element,
         string: assetName
      )
      ```