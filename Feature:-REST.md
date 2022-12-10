## ━ What's the Objective?

Longing for more straightforward, simplistic and optimized version of `fetchRemote` & `callRemote` to increase your productivity? Switch to Assetify's REST module and let us manage it natively for you! 😃

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("rest"))()
```

## ━ APIs

### ━ assetify.rest:fetch() (Shared)
##### @Objective: Retrieve's instance's type.
```lua
local promise: cPromise = assetify.rest:fetch(
  string: method, --"post", "get"
  string: route, --Remote URL
  table: data --(Optional) Note: Mandatory for "post" request
)
```