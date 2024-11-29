## ━ What's the Objective?

Longing for more straightforward, simplistic and optimized version of `fetchRemote` & `callRemote` to increase your productivity? Switch to Assetify's REST module and let us manage it natively for you! 😃

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("rest"))()
```

## ━ APIs

### ━ assetify.rest:get() (Shared)
##### @Objective: Executes a GET request on specified URL.
```lua
local promise: cPromise = assetify.rest:get(
  string: route, --Remote URL
  int: timeout --(Optional),
  table: headers --(Optional),
  table: credentials --(Optional) Essentially required for protected requests.
)
```

---

### ━ assetify.rest:post() (Shared)
##### @Objective: Executes a POST request on specified URL.
```lua
local promise: cPromise = assetify.rest:post(
  string: route, --Remote URL
  table: data,
  int: timeout --(Optional),
  table: headers --(Optional),
  table: credentials --(Optional) Essentially required for protected requests.
)
```