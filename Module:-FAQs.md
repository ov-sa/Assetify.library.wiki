### ━ Can i use Assetify if i want to use default map?
#### Sure, you just go ahead and disable [**removeWorld**](https://github.com/ov-sa/Assetify-Library/blob/main/%5BLibrary%5D/assetify_library/settings/client.lua#L17) by changing it to `false`.

---

### ━ Will custom map cause lag?
#### No, we've implemented custom occlusions& streamer for custom objects highly performing over your expectations. By default MTA doesn't support occlusions neither for custom objects(Inclusive of LODs which are even worser). We've spent a month testing this heavily multiple times. Beyond this the lag factors also depends on your model quality, poly count, collision topology etc.