## » What's the Objective?

Assetify offers virtual rendering pipeline alongside default to enhance graphics (Optional). Some shared rendering functions are bundled within the same module as well to make migrating easier.

## » How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("renderer"))()
```

## » APIs

   * ##  assetify.renderer.isVirtualRendering() (Client)
      ✨ *Retrieves virtual rendering's state.*
      ```lua
      local bool: result = assetify.renderer.isVirtualRendering()
      ```

   * ##  assetify.renderer.setVirtualRendering() (Client)
      ✨ *Sets virtual rendering's state.*
      ```lua
      local bool: result = assetify.renderer.setVirtualRendering(
         bool: state,
         table: rtModes
      )
      ```

   * ##  assetify.renderer.getVirtualSource() (Client)
      ✨ *Fetches virtual source.*
      ```lua
      local element: cSource = assetify.renderer.getVirtualSource()
      ```

   * ##  assetify.renderer.getVirtualRTs() (Client)
      ✨ *Fetches virtual RTs.*
      ```lua
      local table: cVRTs = assetify.renderer.getVirtualRTs()
      ```

   * ##  assetify.renderer.isTimeSynced() (Client)
      ✨ *Retrieves time-sync's state.*
      ```lua
      local bool: result = assetify.renderer.isTimeSynced()
      ```

   * ##  assetify.renderer.setTimeSync() (Client)
      ✨ *Sets time-sync's state.*
      ```lua
      local bool: result = assetify.renderer.setTimeSync(
         bool: state
      )
      ```

   * ##  assetify.renderer.setServerTick() (Client)
      ✨ *Syncs server's tick.*
      ```lua
      local bool: result = assetify.renderer.setServerTick(
         float: tick
      )
      ```

   * ##  assetify.renderer.setMinuteDuration() (Client)
      ✨ *Syncs minute duration (Milliseconds in a minute).*
      ```lua
      local bool: result = assetify.renderer.setMinuteDuration(
         float: duration
      )
      ```

   * ##  assetify.renderer.getAntiAliasing() (Client)
      ✨ *Retrieves anti-aliasing intensity.*
      ```lua
      local float: result = assetify.renderer.getAntiAliasing()
      ```

   * ##  assetify.renderer.setAntiAliasing() (Client)
      ✨ *Sets anti-aliasing intensity.*
      ```lua
      local bool: result = assetify.renderer.setAntiAliasing(
         float: intensity
      )
      ```

   * ##  assetify.renderer.isEmissiveMode() (Client)
      ✨ *Retrieves emissive mode's state.*
      ```lua
      local bool: result = assetify.renderer.isEmissiveMode()
      ```

   * ##  assetify.renderer.setEmissiveMode() (Client)
      ✨ *Sets emissive mode's state.
      ```lua
      local bool: result = assetify.renderer.setEmissiveMode(
         bool: state
      )
      ```

   * ##  assetify.renderer.isDynamicSky() (Client)
      ✨ *Retrieves dynamic sky's state.*
      ```lua
      local bool: result = assetify.renderer.isDynamicSky()
      ```

   * ##  assetify.renderer.setDynamicSky() (Client)
      ✨ *Sets dynamic sky's state.*
      ```lua
      local bool: result = assetify.renderer.setDynamicSky(
         bool: state
      )
      ```

   * ##  assetify.renderer.isDynamicPrelights() (Client)
      ✨ *Retrieves dynamic prelights' state.*
      ```lua
      local bool: result = assetify.renderer.isDynamicPrelights()
      ```

   * ##  assetify.renderer.setDynamicPrelights() (Client)
      ✨ *Sets dynamic prelights' state.*
      ```lua
      local bool: result = assetify.renderer.setDynamicPrelights(
         bool: state
      )
      ```

   * ##  assetify.renderer.getDynamicSunColor() (Client)
      ✨ *Retrieves dynamic sun's color.*
      ```lua
      local float: r, float: g, float: b = assetify.renderer.getDynamicSunColor()
      ```

   * ##  assetify.renderer.setDynamicSunColor() (Client)
      ✨ *Sets dynamic sun's color.*
      ```lua
      local bool: result = assetify.renderer.setDynamicSunColor(
         float: r,
         float: g,
         float: b
      )
      ```

   * ##  assetify.renderer.isDynamicStars() (Client)
      ✨ *Retrieves dynamic stars' state.*
      ```lua
      local bool: result = assetify.renderer.isDynamicStars()
      ```

   * ##  assetify.renderer.setDynamicStars() (Client)
      ✨ *Sets dynamic stars' state.*
      ```lua
      local bool: result = assetify.renderer.setDynamicStars(
         bool: state
      )
      ```

   * ##  assetify.renderer.getDynamicCloudDensity() (Client)
      ✨ *Retrieves dynamic cloud's density.*
      ```lua
      local float: result = assetify.renderer.getDynamicCloudDensity()
      ```

   * ##  assetify.renderer.setDynamicCloudDensity() (Client)
      ✨ *Sets dynamic cloud's density.*
      ```lua
      local bool: result = assetify.renderer.setDynamicCloudDensity(
         float: density
      )
      ```

   * ##  assetify.renderer.getDynamicCloudScale() (Client)
      ✨ *Retrieves dynamic cloud's scale.*
      ```lua
      local float: result = assetify.renderer.getDynamicCloudScale()
      ```

   * ##  assetify.renderer.setDynamicCloudScale() (Client)
      ✨ *Sets dynamic cloud's scale.*
      ```lua
      local bool: result = assetify.renderer.setDynamicCloudScale(
         float: scale
      )
      ```

   * ##  assetify.renderer.getDynamicCloudColor() (Client)
      ✨ *Retrieves dynamic cloud's color.*
      ```lua
      local float: r, float: g, float: b = assetify.renderer.getDynamicCloudColor()
      ```

   * ##  assetify.renderer.setDynamicCloudColor() (Client)
      ✨ *Sets dynamic cloud's color.*
      ```lua
      local bool: result = assetify.renderer.setDynamicCloudColor(
         float: r,
         float: g,
         float: b
      )
      ```

   * ##  assetify.renderer.getTimeCycle() (Client)
      ✨ *Retrieves dynamic sky's timecycle.*
      ```lua
      local table: timecyc = assetify.renderer.getTimeCycle()
      ```

   * ##  assetify.renderer.setTimeCycle() (Client)
      ✨ *Sets dynamic sky's timecycle.*
      > ##### ℹ️ Refer [🔗](https://github.com/ov-sa/Assetify-Library/blob/main/%5BLibrary%5D/assetify_library/utilities/rw/timecyc.rw) to know more about `timecyc` format!
      ```lua
      local bool: result = assetify.renderer.setTimeCycle(
         table: timecyc
      )
      ```