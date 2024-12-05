## » Overview
   Creating plenty of custom events creates unknowingly alot of issues on performance side. Moreover even the `exports` provided by MTA is slower inclusive of `call` which outperforms `exports` but isn't asper our taste. With our networking solution, you can ditch default events and exports & use await/callbacks lllrly as on FiveM. Beyond that we had to do this primarily for our vEngine's network implementation.

## » Importing
   Add the below code globally once in either of the shared `.lua` script of the resource you want to use within:
   ```lua
   loadstring(exports.assetify_library:import("networker"))()
   ```

## » APIs

   * ## assetify.network:getType() - *shared*
      ✨ *Retrieve's instance's type.*
      ```lua
      local string: type = self:getType()
      ```

   * ## assetify.network:create() - *shared*
      ✨ *Creates a new network.*
      ```lua
      local network: cNetwork = assetify.network:create(
         string: name,
         bool: isCallback
      )
      ```

   * ## assetify.network:destroy() - *shared*
      ✨ *Destroys an existing network.*
      ```lua
      local bool: result = self:destroy()
      ```

   * ## assetify.network:fetch() - *shared*
      ✨ *Fetches network from name.*
      ```lua
      local network: cNetwork = assetify.network:fetch(
         string: name,
         bool: isRemote
      )
      ```

   * ## assetify.network:on() - *shared*
      ✨ *Subscribes a handler on a valid network.*
      ```lua
      --Note #1: Non callback networks can have multiple handlers while callback supports only 1 handler
      --Note #2: When Async handling is enabled, first parameter is always a thread instance 
      local bool: result = self:on(
         function: exec,
         table: {
            bool: isAsync = true, --Enabling this makes the handler to run asynchronously
            bool: isPrioritized = true, --Enabling this prioritizes the handler to execute in the order they were registered
            int: subscriptionLimit = 5 --Enabling this limits the number of subscription
         }
      )
      ```

   * ## assetify.network:off() - *shared*
      ✨ *Unsubscribes a subscribed handler from the network.*
      ```lua
      local bool: result = self:off(
         function: exec
      )
      ```

   * ## assetify.network:emit() - *shared*
      ✨ *Emits to a network.*

      - **Syntax #1**
         ```lua
         --Local (Client -> Client / Server -> Server)
         local bool: result = assetify.network:emit(
            string: name,
            bool: isRemote = false,
            ~: ...arguments
         )

         --Client -> Server
         local bool: result = assetify.network:emit(
            string: name,
            bool: isRemote = true,
            bool: isLatent,
            ~: ...arguments
         )

         --Server -> Client
         local bool: result = assetify.network:emit(
            string: name,
            bool: isRemote = true,
            bool: isLatent,
            player: isReceiver,
            ~: ...arguments
         )
         ```

      - **Syntax #2**
         ```lua
         --Local (Client -> Client / Server -> Server)
         local bool: result = self:emit(
            ~: ...arguments
         )
         ```

   * ## assetify.network:emitCallback() - *shared*
      ✨ *Emits to a network and awaits for its result.*<br>
      🚨*API only executable inside a valid [thread](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Threader)*.

      - **Syntax #1**
         ```lua
         --Local (Client -> Client / Server -> Server)
         local bool: result = assetify.network:emitCallback(
            string: name,
            bool: isRemote = false,
            ~: ...arguments
         )

         --Client -> Server
         local bool: result = assetify.network:emitCallback(
            string: name,
            bool: isRemote = true,
            bool: isLatent,
            ~: ...arguments
         )

         --Server -> Client
         local bool: result = assetify.network:emitCallback(
            string: name,
            bool: isRemote = true,
            bool: isLatent,
            player: isReceiver,
            ~: ...arguments
         )
         ```
   
      - **Syntax #2**
         ```lua
         --Local (Client -> Client / Server -> Server)
         local bool: result = self:emitCallback(
            ~: ...arguments
         )
         ```