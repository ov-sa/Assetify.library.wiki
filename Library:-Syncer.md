## » Overview
   Assetify offers built-in Global & Element Data syncers. You can use these features out of the box, they function based on table buffer & are cross resource! Not to mention MTA's `setElementData` & `getElementData` APIs are **TRASH** 🗑️

## » Importing
   It's already imported by default whenever you import `assetify`. You need to declare the below globally only once:
   ```lua
   loadstring(exports.assetify_library:import())()
   ```

## » APIs
   * ## assetify.syncer.setGlobalData() - *shared*
      ✨ *Sets a global data's value.*
      > ##### ℹ️ You can track any data changes via [Assetify:onGlobalDataChange](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-Events#-assetifyonglobaldatachange-shared) as per your requirements!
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
      ✨ *Sets a element's data's value.*
      > ##### ℹ️ You can track any data changes via [Assetify:onEntityDataChange](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-Events#-assetifyonentitydatachange-shared) as per your requirements!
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