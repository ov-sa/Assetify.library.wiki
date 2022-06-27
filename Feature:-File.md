## ━ What's the Objective?

File module simulates file system as may have been observed in other languages (`Javascript` for example). This custom modification of the built in `file` module was essentially needed for us due to MTA not being capable of supporting relative file paths (Cringe?🤣)

## ━ How to Import?

It gets imported automatically by default whenever you initialize `assetify`.

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import())()
```

## ━ APIs
### ━ file.exists() (Shared)
##### @Objective: Verifies whether the specified file exists.
```lua
local bool: result = file.exists(
  string: path
)
```

---

### ━ file.delete() (Shared)
##### @Objective: Deletes the specified file.
```lua
local bool: result = file.delete(
  string: path
)
```

---

### ━ file.read() (Shared)
##### @Objective: Retrieves specified path's buffer data.
```lua
local string: result = file.read(
  string: path
)
```

---

### ━ table.unpack() (Shared)
##### @Objective: Unpacks all ordered values from an existing table.
```lua
local string: result = table.unpack(
  table: baseTable
)
```

---

### ━ table.clone() (Shared)
##### @Objective: Clones an existing table.
```lua
local table: result = table.clone(
  table: baseTable,
  bool: isRecursive --(Optional) Enabling this recursively clones all deeply nested tables. (If any)
)
```