## » Overview
   Matrices are structured arrays of numbers or variables arranged in rows and columns, serving as a powerful tool in various fields of mathematics and applied sciences. They facilitate the representation and manipulation of multiple coordinates, streamlining complex calculations and problem-solving processes. Their versatility extends beyond mathematics, playing a crucial role in computer graphics where they are employed to model the positioning and rotation of elements within a digital environment.

   By leveraging the efficiency of matrices, professionals can enhance computational workflows, enabling more effective modeling, simulations, and transformations in both theoretical and practical applications.

## » Importing
   It's already imported by default whenever you import `assetify`. You need to declare the below globally only once:
   ```lua
   loadstring(exports.assetify_library:import())()
   ```

## » Operations

   - ### Addition
      ```lua
      local cMatrix1, cMatrix2 = math.matrix({1, 1, 1, 1}, {1, 1, 1, 1}), math.matrix({2, 2, 2, 2}, {2, 2, 2, 2})
      local resultant = cMatrix1 + cMatrix2
      ```

   - ### Subtraction
      ```lua
      local cMatrix1, cMatrix2 = math.matrix({1, 1, 1, 1}, {1, 1, 1, 1}), math.matrix({2, 2, 2, 2}, {2, 2, 2, 2})
      local resultant = cMatrix1 - cMatrix2
      ```

   - ### Multiplication
      ```lua
      local cMatrix1, cMatrix2 = math.matrix({1, 1, 1, 1}, {1, 1, 1, 1}), math.matrix({2, 2, 2, 2}, {2, 2, 2, 2})
      local resultant = cMatrix1 * cMatrix2
      ```

   - ### Division
      ```lua
      local cMatrix1, cMatrix2 = math.matrix({1, 1, 1, 1}, {1, 1, 1, 1}), math.matrix({2, 2, 2, 2}, {2, 2, 2, 2})
      local resultant = cMatrix1 / cMatrix2
      ```

## » APIs

   * ## math.matrix:getType() - *shared*
      ✨ *Retrieve's instance's type.*
      ```lua
      local string: type = self:getType()
      ```

   * ## math.matrix() - *shared*
      ✨ *Creates a matrix instance.*
      ```lua
      local matrix: cMatrix = math.matrix(
         ~: ...{~float: ...values}
      )
      ```

   * ## math.matrix:destroy() - *shared*
      ✨ *Destroys an existing matrix.*
      ```lua
      local bool: result = self:destroy()
      ```

   * ## math.matrix:scale() - *shared*
      ✨ *Scales matrix w/ specified scale.*
      ```lua
      local matrix: self = self:scale(
         float: scale
      )
      ```

   * ## math.matrix:transform() - *shared*
      ✨ *Transforms a valid location matrix.*
      ```lua
      --Note: All coordinates must be offsets, i.e, they must be relative
      local matrix: cMatrix = self:transform(
         matrix: rotationMatrix,
         float: x,
         float: y,
         float: z
      )
      ```