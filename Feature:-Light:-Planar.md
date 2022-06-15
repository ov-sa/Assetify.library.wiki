## ━ Description

Planar lights are 2D planes virtually forced to face towards the camera to mimic the behaviour of a 3D shape.
![image](https://user-images.githubusercontent.com/103286142/173862770-a1f1dba2-3813-4f9e-bef5-ac40218d696b.png)
![image](https://user-images.githubusercontent.com/103286142/173862851-a15a1a01-3523-4373-9a3f-4fe919470b16.png)
![image](https://user-images.githubusercontent.com/103286142/173862879-244fedf9-bbc2-46b5-83b0-43da1ec1c8f7.png)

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
