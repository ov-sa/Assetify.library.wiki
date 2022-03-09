### ━ Can i use Assetify if i want to use default map?
#### Sure, you just go ahead and disable [**removeWorld**](https://github.com/ov-sa/Assetify-Library/blob/main/%5BLibrary%5D/assetify_library/settings/client.lua#L17) by changing it to `false`.

---

### ━ Will custom map cause lag?
#### No, we've implemented custom occlusions& streamer for custom objects highly performing over your expectations. By default MTA doesn't support occlusions neither for custom objects(Inclusive of LODs which are even worser). We've spent a month testing this heavily multiple times. Beyond this the lag factors also depends on your model quality, poly count, collision topology etc.

---

### ━ Should i use one scene asset for my entire map?
#### We don't recommend that unless your map is small enough. Either way you should split your map into multiple scenes based on map regions which gives you more control for specific ones. For performance reasons we recommend to split wisely b/w prop types and change each prop's scene's `streamingRange` & `enableLODs` asset properties.

---

### ━ Will control maps cause lag for some players?
#### Depends on your player's specifications. Control maps highly rely on just PS which are lightweight enough. However if you still have issues you can use passive control mode which will generate once and bake them as lower resolution texture instead of realtime HD shader.
