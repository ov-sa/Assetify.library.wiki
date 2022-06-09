### ━ Is Assetify a standalone library?
Yes, its completely a standalone library built from ground up with heavy testing.

---

### ━ Does Assetify replace default world models?
Nope, none of the Assetify assets are replacing default models. Everything are just extra addons.

---

### ━ Are Assets synced?
Yes, we have our own built in syncer. You don't have to either mention any assets on library's meta nor have to sync models manually. Just use our [**APIs**](https://github.com/ov-sa/Assetify-Library/wiki/Module:-APIs).

---

### ━ How can I detect when players got all assets downloaded?
You can track using using our below mentioned API on client side:
```lua
local isAssetifyLoaded = assetify.isLoaded()
```
Otherwise you can create a handler to be fired on the client side when the library is loaded successfully as shown below:
```lua
addEventHandler("onAssetifyLoad", root, function()
    print("Assetify successfully loaded")
end)
```

---

### ━ Can I use Assetify if I want to use default map?
Sure, you can just go ahead and disable [**removeWorld**](https://github.com/ov-sa/Assetify-Library/blob/main/%5BLibrary%5D/assetify_library/settings/client.lua#L17) by changing it to `false`.

---

### ━ Will custom map cause lag?
No, we've implemented custom occlusions & streamer for custom objects highly performing better over your expectations. By default MTA doesn't support occlusions for custom objects (Inclusive of LODs which are even worse). We've spent a month testing this heavily multiple times. Beyond this the lag factors also depends on your model quality, poly count, collision topology, chunk size etc.

---

### ━ Should I use one scene asset for my entire map?
We don't recommend that unless your map is small enough. Either way you should split your map into multiple scenes based on map regions which gives you more control for specific ones. For performance reasons we recommend to split wisely b/w prop types and change each prop's scene's `streamRange` & `enableLODs` asset properties.

---

### ━ How do I encrypt my models?
We've built in model encoder. Use `encryptKey` asset property. For example:
```json
{
    "encryptKey": "yourSecureKeyHere"
}
```

---

### ━ Will control maps cause lag for some players?
Depends on your player's PC specifications. Control maps highly rely on just PS which are lightweight enough. However if you still have issues you can use passive control mode which will generate once and bake them as lower resolution texture instead of realtime HD shader.

---

### ━ Why have you built-in Bone Attachment module when there were many popular ones?
None of them suits our level of optimization; We've carefully implemented our port with dynamically controllable sync rate to avoid overusing CPU %. Additionally its integrated w/ our custom streamer to boost performance which isn't provided by other libraries.

---

### ━ What's the use of Thread module?
Most importantly for `Async` operation when you've plenty of executions to be performed on some heavy data which would cause infinite loop termination normally. Essentially its also needed by Async/Await functionality provided within the same module.

---

### ━ Is Assetify's Network module better than MTA's native ones?
Yeah, creating plenty of custom events creates unknowingly alot of issues on performance side. Moreover even the `exports` provided by MTA is slower inclusive of `call` which outperforms `exports` but isn't as per our taste. With our networking solution, you can ditch default events and exports.