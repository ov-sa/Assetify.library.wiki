## ━ What's the Objective?

Lua provides built in `math` module by default, however it lacks certain special vendors & classes that are essentially required for most of the generic cases such as `Quat`, `Matrix` etc; thus, the extension!

## ━ How to Import?

It gets imported automatically by default whenever you initialize `assetify`.

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import())()
```

## ━ Modules

- [**Quat**](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Math:-Quat)
- [**Matrix**](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Math:-Matrix)

## ━ APIs
> ### ℹ️ Note:
> **Our extensions are written with backwards compatibility in mind; Expect your previous code to work as usual! However we recommend upgrading to newer syntax.**

---

### ━ math.round() (Shared)
##### @Objective: Rounds a floating point number by specified decimals.
```lua
local float: result = math.round(
  float: number,
  int: decimals --(Optional) By default its 0 if left unspecified.
)
```

