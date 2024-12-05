## » Overview
   Timer are useful when you've to repeat specific handler at some specified interval for `n` times. MTA's built in Timers are trash for direct usage especially if you've to pass arguments such as tables since by default `Arguments` aren't passed by reference. 

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("timer"))()
   ```

## » APIs

   * ## assetify.timer:getType() - *shared*
      ✨ *Retrieve's instance's type.*
      ```lua
      local string: type = self:getType()
      ```

   * ## assetify.timer:create() - *shared*
      ✨ *Creates a new timer.*
      ```lua
      local timer: cTimer = assetify.timer:create(
         function: exec,
         int: interval,
         int: executions,
         ~: ...arguments
      )
      ```

   * ## assetify.timer:destroy() - *shared*
      ✨ *Destroys an existing timer.*
      ```lua
      local bool: result = self:destroy()
      ```