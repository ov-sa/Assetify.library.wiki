## API Documentation 🌟
Welcome to the Assetify API Documentation! This guide provides an overview of various functions that you can use to manage assets effortlessly. Each function comes with a clear objective and code examples to help you get started swiftly. Let's dive in! 🎉

## • assetify.isLoaded() - _shared_
   _Verifies whether the library is loaded and assets are downloaded._
   ```lua
   local bool: state = assetify.isLoaded()
   ```

## • assetify.isModuleLoaded() - _shared_
   _Verifies whether the library's modules are downloaded and loaded._
   ```lua
   local bool: state = assetify.isModuleLoaded()
   ```

## • assetify.isResourceLoaded() - _shared_
   _Verifies whether the current hooked resource's loaded._
   ```lua
   local bool: state = assetify.isResourceLoaded()
   ```

## • assetify.isResourceFlushed() - _shared_
   _Verifies whether the current hooked resource's flushed._
   ```lua
   local bool: state = assetify.isResourceFlushed()
   ```

## • assetify.isResourceUnloaded() - _shared_
   _Verifies whether the current hooked resource's unloaded._
   ```lua
   local bool: state = assetify.isResourceUnloaded()
   ```

## • assetify.getSerial() - _shared_
   _Retrieves Assetify's serial._
   ```lua
   local ~: serial = assetify.getSerial()
   ```

## • assetify.getVersion() - _shared_
   _Retrieves Assetify's version._
   ```lua
   local ~: version = assetify.getVersion()
   ```

## • assetify.getWebserver() - _shared_
   _Retrieves Assetify's webserver URL._
   ```lua
   local ~: webserver = assetify.getWebserver()
   ```

## • assetify.getAssets() - _shared_
   _Fetches list containing valid assets within specified pack._
   ```lua
   local table: packAssets = assetify.getAssets(
     string: assetType
   )
   ```

## • assetify.getAsset() - _shared_
   _Fetches valid asset's datas._
   ```lua
   local table: cAsset, table: cData = assetify.getAsset(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.getAssetDep() - _shared_
   _Fetches loaded asset's dependency._
   ```lua
   local ~: cDep = assetify.getAssetDep(
     string: assetType,
     string: assetName,
     string: depType,
     ~: depIndex,
     ~: depSubIndex --(Optional)
   )
   ```

## • assetify.getDownloadProgress() - _client_
   _Retrieves library/asset's download progress._
   ```lua
   --Syntax 1: Retrieves overall library's overall progress
   local float: cDownloaded, float: cBandwidth, float: cProgress, float: cETA = assetify.getDownloadProgress()

   --Syntax 2: Retrieves specifically an asset's progress
   local float: cDownloaded, float: cBandwidth, float: cProgress, float: cETA = assetify.getDownloadProgress(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.getResourceDownloadProgress() - _client_
   _Retrieves current hooked resource's download progress._
   ```lua
   local float: cDownloaded, float: cBandwidth, float: cProgress, float: cETA = assetify.getResourceDownloadProgress()
   ```

## • assetify.isAssetLoaded() - _client_
   _Fetches valid asset's load state._
   ```lua
   local bool: state = assetify.isAssetLoaded(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.getAssetID() - _client_
   _Fetches loaded asset's model ID._
   ```lua
   local int: modelID = assetify.getAssetID(
     string: assetType,
     string: assetName,
     string: assetClump
   )
   ```

## • assetify.loadAsset() - _client_
   _Loads a valid unloaded asset._
   ```lua
   local bool: result = assetify.loadAsset(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.unloadAsset() - _client_
   _Unloads a valid loaded asset._
   ```lua
   local bool: result = assetify.unloadAsset(
     string: assetType,
     string: assetName
   )
   ```

## • assetify.loadResource() - _server_
   _Loads hooked resource._
   ```lua
   local bool: result = assetify.loadResource(
     element: player --(Optional) Requests sync/resync of resource for selected clients; Requires resource to be loaded prior to resync request
     table: resourceFiles, --Required only while loading the resource
     bool: isSilent --(Optional) Enabling this prevents auto download unless manually requested for selected clients; Required only while loading the resource
   )
   ```

## • assetify.loadModule() - _shared_
   _Loads modules of a valid asset._
   ```lua
   local bool: result = assetify.loadModule(
     string: assetName,
     table: moduleTypes
   )
   ```

## • assetify.loadAnim() - _client_
   _Loads a valid animation asset on element._
   ```lua
   local bool: result = assetify.loadAnim(
     element: element,
     string: assetName
   )
   ```

## • assetify.unloadAnim() - _client_
   _Unloads a valid animation asset from element._
   ```lua
   local bool: result = assetify.unloadAnim(
     element: element,
    string: assetName
  )
   ```

## • assetify.createShader() - _client_
   _Creates a valid Assetify shader._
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

## • assetify.clearWorld() - _client_
   _Clears native environment._
   ```lua
   local bool: result = assetify.clearWorld()
   ```

## • assetify.restoreWorld() - _client_
   _Restores native environment._
   ```lua
   local bool: result = assetify.restoreWorld()
   ```

## • assetify.toggleOcclusions() - _client_
   _Toggles native occlusions._
   ```lua
   local bool: result = assetify.toggleOcclusions(
     bool: state
   )
   ```

## • assetify.clearModel() - _client_
   _Clears model's buffer and dict._
   ```lua
   local bool: result = assetify.clearModel(
     int: modelID
   )
   ```

## • assetify.restoreModel() - _client_
   _Restores model's buffer and dict._
   ```lua
   local bool: result = assetify.restoreModel(
     int: modelID
   )
   ```

## • assetify.playSound() - _client_
   _Plays a valid sound asset._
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

## • assetify.playSound3D() - _client_
   _Plays a valid sound asset in 3D._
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

## • assetify.setElementAsset() - _shared_
   _Updates element's asset._
   ```lua
   local bool: result = assetify.setElementAsset(
     element: element,
     string: assetType,
     string: assetName,
     string: assetClump, --(Optional)
     table: clumpMaps --(Optional)
   )
   ```

## • assetify.getElementAsset() - _shared_
   _Retrieves element's asset._
   ```lua
   local string: assetType, string: assetName, string: assetClump, table: clumpMaps = assetify.getElementAsset(
     element: element
   )
   ```

## • assetify.setElementAssetTone() - _shared_
   _Updates element's asset's tone._
> ##### ⚠️ Applicable only on a valid clumped asset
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

## • assetify.getElementAssetTone() - _shared_
   _Retrieves element's asset's tone._
> ##### ⚠️ Applicable only on a valid clumped asset
   ```lua
   local table: tone = assetify.getElementAssetTone(
     element: element,
     string: assetType,
     string: assetName,
     string: textureName,
     bool: isBumpTone --(Optional) Enabling this retrieves the tone from bump map if available
   )
   ```