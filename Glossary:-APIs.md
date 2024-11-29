## API Documentation 🌟
Welcome to the Assetify API Documentation! This guide provides an overview of various functions that you can use to manage assets effortlessly. Each function comes with a clear objective and code examples to help you get started swiftly. Let's dive in! 🎉

## • assetify.isLoaded() - *shared*
   ✨*Verifies whether the library's assets are downloaded and loaded.*
   ```lua
   local bool: state = assetify.isLoaded()
   ```

## • assetify.isModuleLoaded() - *shared*
   ✨*Verifies whether the library's modules are downloaded and loaded.*
   ```lua
   local bool: state = assetify.isModuleLoaded()
   ```

## • assetify.isResourceLoaded() - *shared*
   ✨ *Verifies whether the current hooked resource is loaded.*
   ```lua
   local bool: state = assetify.isResourceLoaded()
   ```

## • assetify.isResourceFlushed() - *shared*
   ✨*Verifies whether the current hooked resource is flushed.*
   ```lua
   local bool: state = assetify.isResourceFlushed()
   ```

## • assetify.isResourceUnloaded() - *shared*
   ✨*Verifies whether the current hooked resource is unloaded.*
   ```lua
   local bool: state = assetify.isResourceUnloaded()
   ```

## • assetify.getSerial() - *shared*
   ✨*Retrieves Assetify's serial.*
   ```lua
   local ~: serial = assetify.getSerial()
   ```

## • assetify.getVersion() - *shared*
   ✨*Retrieves Assetify's version.*
   ```lua
   local ~: version = assetify.getVersion()
   ```

## • assetify.getWebserver() - *shared*
   ✨*Retrieves Assetify's webserver URL.*
   ```lua
   local ~: webserver = assetify.getWebserver()
   ```

## • assetify.getAssets() - *shared*
   ✨*Fetches list containing valid assets within specified pack.*
   ```lua
   local table: packAssets = assetify.getAssets(
     string: assetType
   )
   ```

## • assetify.getAsset() - *shared*
   ✨*Fetches valid asset's datas.*
   ```lua
   local table: cAsset, table: cData = assetify.getAsset(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.getAssetDep() - *shared*
   ✨*Fetches loaded asset's dependency.*
   ```lua
   local ~: cDep = assetify.getAssetDep(
     string: assetType,
     string: assetName,
     string: depType,
     ~: depIndex,
     ~: depSubIndex --(Optional)
   )
   ```

## • assetify.getDownloadProgress() - *client*
   ✨*Retrieves library/asset's download progress.*
   ```lua
   --Syntax 1: Retrieves overall library's overall progress
   local float: cDownloaded, float: cBandwidth, float: cProgress, float: cETA = assetify.getDownloadProgress()

   --Syntax 2: Retrieves specifically an asset's progress
   local float: cDownloaded, float: cBandwidth, float: cProgress, float: cETA = assetify.getDownloadProgress(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.getResourceDownloadProgress() - *client*
   ✨*Retrieves current hooked resource's download progress.*
   ```lua
   local float: cDownloaded, float: cBandwidth, float: cProgress, float: cETA = assetify.getResourceDownloadProgress()
   ```

## • assetify.isAssetLoaded() - *client*
   ✨*Fetches valid asset's load state.*
   ```lua
   local bool: state = assetify.isAssetLoaded(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.getAssetID() - *client*
   ✨*Fetches loaded asset's model ID.*
   ```lua
   local int: modelID = assetify.getAssetID(
     string: assetType,
     string: assetName,
     string: assetClump
   )
   ```

## • assetify.loadAsset() - *client*
   ✨*Loads a valid unloaded asset.*
   ```lua
   local bool: result = assetify.loadAsset(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.unloadAsset() - *client*
   ✨*Unloads a valid loaded asset.*
   ```lua
   local bool: result = assetify.unloadAsset(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.loadResource() - *server*
   ✨*Loads hooked resource.*
   ```lua
   local bool: result = assetify.loadResource(
     element: player --(Optional) Requests sync/resync of resource for selected clients; Requires resource to be loaded prior to resync request
     table: resourceFiles, --Required only while loading the resource
     bool: isSilent --(Optional) Enabling this prevents auto download unless manually requested for selected clients; Required only while loading the resource
   )
   ```

## • assetify.loadModule() - *shared*
   ✨*Loads modules of a valid asset.*
   ```lua
   local bool: result = assetify.loadModule(
     string: assetName,
     table: moduleTypes
   )
   ```

## • assetify.loadAnim() - *client*
   ✨*Loads a valid animation asset on element.*
   ```lua
   local bool: result = assetify.loadAnim(
     element: element,
     string: assetName
   )
   ```

## • assetify.unloadAnim() - *client*
   ✨*Unloads a valid animation asset from element.*
   ```lua
   local bool: result = assetify.unloadAnim(
     element: element,
    string: assetName
  )
   ```

## • assetify.createShader() - *client*
   ✨*Creates a valid Assetify shader.*
   ```lua
   local shader: cShader = assetify.createShader(
     element: element, --(Optional)
     string: shaderCategory,
     string: shaderName,
     string: textureName, --(Optional) Used only when isStandalone is not enabled
     table: shaderTextures,
     table: shaderInputs,
     table: rwCache,
     table: shaderMaps, --(Optional)
     int: shaderPriority, --(Optional)
     float: shaderDistance, --(Optional)
     bool: isStandalone --(Optional) Enabling this prevents shader from being applied on world elements
   )
   ```

## • assetify.clearWorld() - *client*
   ✨*Clears native environment.*
   ```lua
   local bool: result = assetify.clearWorld()
   ```

## • assetify.restoreWorld() - *client*
   ✨*Restores native environment.*
   ```lua
   local bool: result = assetify.restoreWorld()
   ```

## • assetify.toggleOcclusions() - *client*
   ✨*Toggles native occlusions.*
   ```lua
   local bool: result = assetify.toggleOcclusions(
     bool: state
   )
   ```

## • assetify.clearModel() - *client*
   ✨*Clears model's buffer and dict.*
   ```lua
   local bool: result = assetify.clearModel(
     int: modelID
   )
   ```

## • assetify.restoreModel() - *client*
   ✨*Restores model's buffer and dict.*
   ```lua
   local bool: result = assetify.restoreModel(
     int: modelID
   )
   ```

## • assetify.playSound() - *client*
   ✨*Plays a valid sound asset.*
   ```lua
   local sound: cSound = assetify.playSound(
     string: assetName,
     string: soundCategory,
     int: soundIndex,
     float: soundVolume,
     bool: isScoped,
     bool: isLooped
   )
   ```

## • assetify.playSound3D() - *client*
   ✨*Plays a valid sound asset in 3D.*
   ```lua
   local sound: cSound = assetify.playSound3D(
     string: assetName,
     string: soundCategory,
     int: soundIndex,
     float: soundVolume,
     bool: isScoped,
     float: posX,
     float: posY,
     float: posZ,
     bool: isLooped
   )
   ```

## • assetify.setElementAsset() - *shared*
   ✨*Updates element's asset.*
   ```lua
   local bool: result = assetify.setElementAsset(
     element: element,
     string: assetType,
     string: assetName,
     string: assetClump, --(Optional)
     table: clumpMaps --(Optional)
   )
   ```

## • assetify.getElementAsset() - *shared*
   ✨*Retrieves element's asset.*
   ```lua
   local string: assetType, string: assetName, string: assetClump, table: clumpMaps = assetify.getElementAsset(
     element: element
   )
   ```

## • assetify.setElementAssetTone() - *shared*
   ✨*Updates element's asset's tone.*<br>
   🚨 *Applicable only on a valid clumped asset.*
   ```lua
   local bool: state = assetify.setElementAssetTone(
     element: element,
     string: assetType,
     string: assetName,
     string: textureName,
     table: tone: {
       number: brightness, --Range: 0 - 100
       number: contrast --Range: 0 - 100
     },
     bool: isBumpTone --(Optional) Enabling this applies the specified tone on bump map if available
   )
   ```

## • assetify.getElementAssetTone() - *shared*
   ✨*Retrieves element's asset's tone.*
   <br>
   🚨 *Applicable only on a valid clumped asset.*
   ```lua
   local table: tone = assetify.getElementAssetTone(
     element: element,
     string: assetType,
     string: assetName,
     string: textureName,
     bool: isBumpTone --(Optional) Enabling this retrieves the tone from bump map if available
   )
   ```