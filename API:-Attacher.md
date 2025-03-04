## » Overview
   Assetify's attachment module serves as a robust framework for managing entity attachments, enabling users to seamlessly control and customize various elements on demand.

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("attacher"))()
   ```

## » APIs

   * ## assetify.attacher.setAttachment() - *client*
      ✨ *Attaches an element to a valid parent's bone.*
      ```lua
      local bool: result = assetify.attacher.setAttachment(
         element: element,
         element: parent,
         float: offX, --Optional: Defaults to 0 if omitted.
         float: offY, --Optional: Defaults to 0 if omitted.
         float: offZ, --Optional: Defaults to 0 if omitted.
         float: rotX, --Optional: Defaults to 0 if omitted.
         float: rotY, --Optional: Defaults to 0 if omitted.
         float: rotZ --Optional: Defaults to 0 if omitted.
      )
      ```

   * ## assetify.attacher.setDetachment() - *client*
      ✨ *Detaches an element from attached parent.*
      ```lua
      local bool: result = assetify.attacher.setDetachment(
         element: element
      )
      ```

   * ## assetify.attacher.clearAttachment() - *client*
      ✨ *Clears element's/parent's attachments.*
      ```lua
      local bool: result = assetify.attacher.clearAttachment(
         element: element
      )
      ```