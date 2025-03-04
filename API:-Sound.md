## • assetify.sound.play - *client*
   ✨*Plays a valid sound asset.*
   ```lua
   local sound: cSound = assetify.sound.play(
     string: assetName,
     string: soundCategory,
     int: soundIndex,
     float: soundVolume,
     bool: isScoped,
     bool: isLooped
   )
   ```

## • assetify.sound.play3D - *client*
   ✨*Plays a valid sound asset in 3D.*
   ```lua
   local sound: cSound = assetify.sound.play3D(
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