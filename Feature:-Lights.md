## ━ What's the Objective?

Assetify offers virtual lightning module powered by custom rendering pipeline to give better visuals in contrast to default lights. All provided light types supports occlusion culling & are integrated w/ Assetify streamer to boost performance.

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("lights"))()
```

## ━ Lights