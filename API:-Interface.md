## » Overview
   Assetify provides a suite of API functionalities designed to include customizable input and scroll events, allowing users to seamlessly integrate these features into their external resources without the need for manual scripting. Additionally, the Interface module incorporates intelligent memory management such as automatically collect unused fonts/textures etc to free them after a designated idle period, thereby enhancing memory efficiency and ensuring a streamlined performance.

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("interface"))()
   ```

## » APIs

   * ## assetify.interface.isCursorVisible - *client*
      ✨ *Retrieves cursor's absolute position.*
      ```lua
      local bool: result = assetify.interface.isCursorVisible()
      ```

   * ## assetify.interface.isCursorVisible - *client*
      ✨ *Retrieves cursor's absolute position.*
      ```lua
      local bool: result = assetify.interface.setCursorVisible(
        string: resource,
        string: ref,
        bool: state,
        bool: reset
      )
      ```

   * ## assetify.interface.getCursorPosition - *client*
      ✨ *Retrieves cursor's absolute position.*
      ```lua
      local float: x, float: y, float: world_x, float: world_y, float: world_z = assetify.interface.getCursorPosition()
      ```

   * ## assetify.interface.isCursorAtPosition - *client*
      ✨ *Verifies cursor's position.*
      ```lua
      local bool: state = assetify.interface.isCursorAtPosition(
        float: x,
        float: y,
        float: width,
        float: height
      )
      ```

   * ## assetify.interface.createFont - *client*
      ✨ *Creates font instance.*<br>
      🚨 *This entity is automatically collected and deleted post 3 seconds of inactivity to optimize memory management. Therefore, if you wish to retain it, you will need to call it each time you intend to use it rather than relying on caching.*
      ```lua
      local font: cFont = assetify.interface.createFont(
         string: path,
         float: size
      )
      ```

   * ## assetify.interface.isKeyOnHold- *client*
      ✨ *Verifies whether a key is pressed.*
      ```lua
      local bool: state = assetify.interface.isKeyOnHold(
         string: key
      )
      ```

   * ## assetify.interface.isKeyClicked- *client*
      ✨ *Verifies whether a key is clicked.*
      ```lua
      local bool: state = assetify.interface.isKeyClicked(
         string: key
      )
      ```

   * ## assetify.interface.isMouseScrolled - *client*
      ✨ *Verifies whether mouse is scrolled.*
      ```lua
      local string: state = assetify.interface.isMouseScrolled()
      ```

   * ## assetify.interface.registerKeyClick - *client*
      ✨ *Registers key's click state.*
      ```lua
      local bool: state = assetify.interface.registerKeyClick(
         string: key
      )
      ```

   * ## assetify.interface.registerMouseScroll - *client*
      ✨ *Registers mouse's scroll state.*
      ```lua
      local bool: state = assetify.interface.registerMouseScroll()
      ```