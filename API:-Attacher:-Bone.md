## » Overview
   Assetify's sub-attachment module streamlining the process of bone attachments effectively.

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("attacher"))()
   ```

## » Available Bones
   ```lua
   --Source: https://wiki.multitheftauto.com/wiki/Bone_IDs
   {1, 2, 3, 4, 5, 6, 7, 8, 21, 22, 23, 24, 25, 26, 31, 32, 33, 34, 35, 36, 41, 42, 43, 44, 51, 52, 53, 54}
   ```

## » APIs

   * ## assetify.attacher.setBoneAttach() - *shared*
      ✨ *Attaches an element to a valid parent's bone.*
      ```lua
      local bool: result = assetify.attacher.setBoneAttach(
         element: element,
         element: parent,
         table: {
            id = yourParentBoneIDHere,
            position = {x = 0, y = 0, z = 0}, --Optional
            rotation = {x = 0, y = 0, z = 0, relative = false} --Optional
         }
      )
      ```

   * ## assetify.attacher.setBoneDetach() - *shared*
      ✨ *Detaches an element from attached parent.*
      ```lua
      local bool: result = assetify.attacher.setBoneDetach(
         element: element
      )
      ```

   * ## assetify.attacher.setBoneRefresh() - *shared*
      ✨ *Refreshes attached element's attachment datas.*
      ```lua
      local bool: result = assetify.attacher.setBoneRefresh(
         element: element,
         table: {
            id = yourParentBoneIDHere,
            position = {x = 0, y = 0, z = 0}, --Optional
            rotation = {x = 0, y = 0, z = 0, relative = false} --Optional
         }
      )
      ```

   * ## assetify.attacher.clearBoneAttach() - *shared*
      ✨ *Clears element's/parent's bone attachments.*
      ```lua
      local bool: result = assetify.attacher.clearBoneAttach(
         element: element
      )
      ```