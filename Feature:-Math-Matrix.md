## ━ What's the Objective?



## ━ How to Import?

It gets imported automatically by default whenever you initialize `assetify`.

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import())()
```

## ━ Operations

### Addition
```lua
local cMatrix1, cMatrix2 = math.matrix({1, 1, 1, 1}, {1, 1, 1, 1}), math.matrix({2, 2, 2, 2}, {2, 2, 2, 2})
local resultant = cMatrix1 + cMatrix2
```

### Subtraction
```lua
local cMatrix1, cMatrix2 = math.matrix({1, 1, 1, 1}, {1, 1, 1, 1}), math.matrix({2, 2, 2, 2}, {2, 2, 2, 2})
local resultant = cMatrix1 - cMatrix2
```

### Multiplication
```lua
local cMatrix1, cMatrix2 = math.matrix({1, 1, 1, 1}, {1, 1, 1, 1}), math.matrix({2, 2, 2, 2}, {2, 2, 2, 2})
local resultant = cMatrix1 * cMatrix2
```

### Division
```lua
local cMatrix1, cMatrix2 = math.matrix({1, 1, 1, 1}, {1, 1, 1, 1}), math.matrix({2, 2, 2, 2}, {2, 2, 2, 2})
local resultant = cMatrix1 / cMatrix2
```

## ━ APIs

### ━ math.matrix:getType() (Shared)
##### @Objective: Retrieve's instance's type.
```lua
local string: type = self:getType()
```

---

### ━ math.matrix() (Shared)
##### @Objective: Creates a matrix instance.
```lua
local matrix: cMatrix = math.matrix(
  ~: ...{~float: ...values}
)
```

---

### ━ math.matrix:destroy() (Shared)
##### @Objective: Destroys an existing matrix.
```lua
local bool: result = self:destroy()
```

---

### ━ math.matrix:scale() (Shared)
##### @Objective: Scales matrix w/ specified scale.
```lua
local matrix: self = self:scale(
  float: scale
)
```

---

### ━ math.matrix:transform() (Shared)
##### @Objective: Transforms a valid location matrix.
```lua
local matrix: self = self:transform(
  matrix: rotationMatrix,
  float: x, --Note: All coordinates must be relative
  float: y, --Note: All coordinates must be relative
  float: z --Note: All coordinates must be relative
)
```