## ━ What's the Objective?

None of public 3rd party or built it attachments (bone-attachment etc) resources meets/suits our criteria of optimization; We've carefully implemented our port with dynamically controllable sync rate to avoid overusing CPU %. Moreover, Its integrated w/ our custom streamer to boost performance which none of those built-in or public ones provide 🤷‍♀️

## ━ How to Import?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("attacher"))()
```

## ━ APIs

### ━ assetify.attacher.setAttachment() (Shared)
##### @Objective: Attaches an element to a valid parent's bone.
```lua
local bool: result = assetify.attacher.setAttachment(
  element: element,
  element: parent,
  table: boneData
)
```

---

### ━ assetify.attacher.setDetachment() (Shared)
##### @Objective: Detaches an element from attached parent.
```lua
local bool: result = assetify.attacher.setDetachment(
  element: element
)
```

---

### ━ assetify.attacher.clearAttachment() (Shared)
##### @Objective: Clears element's/parent's attachments.
```lua
local bool: result = assetify.attacher.clearAttachment(
  element: element
)
```