## » Overview
   Assetify's attachment module serves as a robust framework for managing entity attachments, enabling users to seamlessly control and customize various elements on demand.

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("attacher"))()
   ```

## » Modules

- [**Bone**](https://github.com/ov-sa/Assetify-Library/wiki/Library:-Math:-Matrix)

## » APIs

   * ## assetify.attacher.setAttachment() - *client*
      ✨ *Attaches an element to a valid parent's bone.*
      ```lua
      local bool: result = assetify.attacher.setAttachment(
         element: element,
         element: parent,
         float: offX, --Optional
         float: offY, --Optional
         float: offZ, --Optional
         float: rotX, --Optional
         float: rotY, --Optional
         float: rotZ --Optional
      )
      ```

   * ## assetify.attacher.setBoneAttach() - *shared*
      ✨ *Attaches an element to a valid parent's bone.*
      ```lua
      local bool: result = assetify.attacher.setBoneAttach(
         element: element,
         element: parent,
         table: boneData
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
         table: boneData
      )
      ```

   * ## assetify.attacher.clearBoneAttach() - *shared*
      ✨ *Clears element's/parent's bone attachments.*
      ```lua
      local bool: result = assetify.attacher.clearBoneAttach(
         element: element
      )
      ```