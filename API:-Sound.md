## • assetify.playSound - *client*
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

## • assetify.playSound3D - *client*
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