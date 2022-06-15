## ━ Description

Planar lights are 2D planes virtually forced to face towards the camera to mimic the behaviour of a 3D shape.

## ━ APIs

### ━ assetify.light.planar.create() (Client)
##### @Objective: Creates a planar light.
```lua
local light: cLight = assetify.light.planar.create(
  string: lightType,
  table: lightData,
  table: shaderInputs,
  bool: isScoped,
  bool: isDefaultStreamer
)
```

---

### ━ assetify.light.planar.setResolution() (Client)
##### @Objective: Sets planar light's resolution.
```lua
local bool: result = assetify.light.planar.setResolution(
  light: cLight,
  float: resolution
)
```

---

### ━ assetify.light.planar.setTexture() (Client)
##### @Objective: Sets planar light's texture.
```lua
local bool: result = assetify.light.planar.setTexture(
  light: cLight,
  element: texture
)
```

---

### ━ assetify.light.planar.setColor() (Client)
##### @Objective: Sets planar light's color.
```lua
local bool: result = assetify.light.planar.setColor(
  light: cLight,
  int: r,
  int: g,
  int: b,
  int: a
)
```
