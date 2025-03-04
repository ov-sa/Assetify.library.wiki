## » Overview
   Assetify provides integrated Global and Element Data synchronization features that are ready for immediate use. These functionalities operate on a table buffer and are compatible across various resources. Furthermore, we believe that MTA's setElementData and getElementData APIs fall short of expectations.

## » Importing
   It's already imported by default whenever you import `assetify`. You need to declare the below globally only once:
   ```lua
   loadstring(exports.assetify_library:import())()
   ```

## » APIs
   * ## assetify.syncer.setGlobalData() - *shared*
      ✨ *Sets a global data's value.*<br>
      🚨 *You can track any data changes via [Assetify:onGlobalDataChange](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-Events#-assetifyonglobaldatachange-shared) as per your requirements!*
      ```lua
      local bool: result = assetify.syncer.setGlobalData(
         string: data,
         ~: value,
         bool: isSync
      )
      ```

   * ## assetify.syncer.getGlobalData() - *shared*
      ✨ *Retrieves specified global data's value.*
      ```lua
      local bool: result = assetify.syncer.getGlobalData(
         string: data
      )
      ```

   * ## assetify.syncer.getAllGlobalDatas() - *shared*
      ✨ *Retrieves all stored global datas.*
      ```lua
      local table: result = assetify.syncer.getAllGlobalDatas()
      ```

   * ## assetify.syncer.setEntityData() - *shared*
      ✨ *Sets a element's data's value.*<br>
      🚨 *Client side setters aren't synced for security reasons.*
      🚨 *You can track any data changes via [Assetify:onEntityDataChange](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-Events#-assetifyonentitydatachange-shared) as per your requirements!*<br>
      ```lua
      local bool: result = assetify.syncer.setEntityData(
         element: element,
         string: data,
         ~: value,
         bool: isSync
      )
      ```

   * ## assetify.syncer.getEntityData() - *shared*
      ✨ *Retrieves specified element's data's value.*
      ```lua
      local bool: result = assetify.syncer.getEntityData(
         element: element,
         string: data
      )
      ```

   * ## assetify.syncer.getAllEntityDatas() - *shared*
      ✨ *Retrieves specified element's all stored entity datas.*
      ```lua
      local table: result = assetify.syncer.getAllEntityDatas(
         element: element
      )
      ```