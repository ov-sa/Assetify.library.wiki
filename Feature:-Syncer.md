## ━ What's the Objective?

Assetify offers built-in Global & Element Data syncers. You can use these features out of the box, they function based on table buffer & are cross resource! Not to mention MTA's `setElementData` & `getElementData` APIs are **TRASH** 🗑️

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("syncer"))()
```

## ━ APIs
> ### ⚠️ Disclaimer:
> **Client-Side setters aren't synced**

### ━ assetify.syncer.setGlobalData() (Shared)
##### @Objective: Sets a global data's value.
> ##### ℹ️ You can track any data changes via [Assetify:onGlobalDataChange](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-Events#-assetifyonglobaldatachange-shared) as per your requirements!
```lua
local bool: result = assetify.syncer.setGlobalData(
  string: data,
  ~: value,
  bool: isSync
)
```

---

### ━ assetify.syncer.getGlobalData() (Shared)
##### @Objective: Retrieves specified global data's value.
```lua
local bool: result = assetify.syncer.getGlobalData(
  string: data
)
```

---

### ━ assetify.syncer.getAllGlobalDatas() (Shared)
##### @Objective: Retrieves all stored global datas.
```lua
local table: result = assetify.syncer.getAllGlobalDatas()
```

---

### ━ assetify.syncer.setEntityData() (Shared)
##### @Objective: Sets a element's data's value.
> ##### ℹ️ You can track any data changes via [Assetify:onEntityDataChange](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-Events#-assetifyonentitydatachange-shared) as per your requirements!
```lua
local bool: result = assetify.syncer.setEntityData(
  element: element,
  string: data,
  ~: value,
  bool: isSync
)
```

---

### ━ assetify.syncer.getEntityData() (Shared)
##### @Objective: Retrieves specified element's data's value.
```lua
local bool: result = assetify.syncer.getEntityData(
  element: element,
  string: data
)
```

---

### ━ assetify.syncer.getAllEntityDatas() (Shared)
##### @Objective: Retrieves specified element's all stored entity datas.
```lua
local table: result = assetify.syncer.getAllEntityDatas(
  element: element
)
```