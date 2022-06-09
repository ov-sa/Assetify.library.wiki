## ━ APIs
> ### ⚠️ Disclaimer:
> **Use these APIs client-side won't auto sync to server** 👉🏻 

### ━ assetify.setGlobalData() (Shared)
##### @Objective: Sets a global data's value.
```lua
local bool: result = assetify.setGlobalData(
  string: data,
  ~: value
)
```

---

### ━ assetify.getGlobalData() (Shared)
##### @Objective: Retrieves specified global data's value.
```lua
local bool: result = assetify.getGlobalData(
  string: data
)
```

---

### ━ assetify.setElementData() (Shared)
##### @Objective: Sets a element's data's value.
```lua
local bool: result = assetify.setElementData(
  element: element,
  string: data,
  ~: value
)
```

---

### ━ assetify.getElementData() (Shared)
##### @Objective: Retrieves specified element's data's value.
```lua
local bool: result = assetify.getElementData(
  element: element,
  string: data
)
```