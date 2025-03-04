## » Overview
   todo.

## » Importing
   It's already imported by default whenever you import `assetify`. You need to declare the below globally only once:
   ```lua
   loadstring(exports.assetify_library:import())()
   ```

## » APIs

   * ## assetify.world.clear - *client*
      ✨*Clears native environment.*
      ```lua
      local bool: result = assetify.world.clear()
      ```

   * ## assetify.world.restore - *client*
      ✨*Restores native environment.*
      ```lua
      local bool: result = assetify.world.restore()
      ```

   * ## assetify.world.toggleOcclusions - *client*
      ✨*Toggles native occlusions.*
      ```lua
      local bool: result = assetify.world.toggleOcclusions(
         bool: state
      )
      ```

   * ## assetify.world.clearModel - *client*
      ✨*Clears model's buffer and dict.*
      ```lua
      local bool: result = assetify.world.clearModel(
         int: modelID
      )
      ```

   * ## assetify.world.restoreModel - *client*
      ✨*Restores model's buffer and dict.*
      ```lua
      local bool: result = assetify.world.restoreModel(
         int: modelID
      )
      ```