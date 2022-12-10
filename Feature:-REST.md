## ━ What's the Objective?

Creating plenty of custom events creates unknowingly alot of issues on performance side. Moreover even the `exports` provided by MTA is slower inclusive of `call` which outperforms `exports` but isn't asper our taste. With our networking solution, you can ditch default events and exports & use await/callbacks lllrly as on FiveM. Beyond that we had to do this primarily for our vEngine's network implementation.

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