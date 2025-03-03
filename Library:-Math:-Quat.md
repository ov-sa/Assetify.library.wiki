## » Overview
  Quaternions are simplified representation of complex
  numbers on 4 dimensions (1 real & 3 imaginary dimensions). Quats widely known for representing rotations precisely have special desirable properties compared to other form of representation such as 'Euler', 'Matrix' where you would end up with bottleneck due to Gimbal locks. Beside rotations quats are also pretty useful for generic math. 

  If you still have no idea how useful they are or where to apply/utilize them in the right way, then make sure to read: https://math.dartmouth.edu/~jvoight/quat-book.pdf

## » Importing
   It's already imported by default whenever you import `assetify`. You need to declare the below globally only once:
   ```lua
   loadstring(exports.assetify_library:import())()
   ```

## » Operations

   - ### Addition
      ```lua
      local cQuat1, cQuat2 = math.quat(1, 1, 1, 1), math.quat(2, 2, 2, 2)
      local resultant = cQuat1 + cQuat2
      ```

   - ### Subtraction
      ```lua
      local cQuat1, cQuat2 = math.quat(1, 1, 1, 1), math.quat(2, 2, 2, 2)
      local resultant = cQuat1 - cQuat2
      ```

   - ### Multiplication
      ```lua
      --Note: Quaternion multiplications aren't commutative!
      local cQuat1, cQuat2 = math.quat(1, 1, 1, 1), math.quat(2, 2, 2, 2)
      local resultant = cQuat1 * cQuat2
      ```

   - ### Division
      ```lua
      local cQuat1, cQuat2 = math.quat(1, 1, 1, 1), math.quat(2, 2, 2, 2)
      local resultant = cQuat1 / cQuat2
      ```

## » APIs

   * ## math.quat:getType() - *shared*
      ✨ *Retrieve's instance's type.*
      ```lua
      local string: type = self:getType()
      ```

   * ## math.quat() - *shared*
      ✨ *Creates a quaternion instance.*
      ```lua
      local quat: cQuat = math.quat(
      float: x,
      float: y,
      float: z,
      float: w
      )
      ```

   * ## math.quat:destroy() - *shared*
      ✨ *Destroys an existing quat.*
      ```lua
      local bool: result = self:destroy()
      ```

   * ## math.quat:scale() - *shared*
      ✨ *Scales quat w/ specified scale.*
      ```lua
      local quat: self = self:scale(
      float: scale
      )
      ```

   * ## math.quat:setAxisAngle() - *shared*
      ✨ *Sets quat's axis angles.*
      ```lua
      local quat: self = self:setAxisAngle(
      float: x,
      float: y,
      float: z,
      float: angle
      )
      ```

   * ## math.quat:fromAxisAngle() - *shared*
      ✨ *Creates a quat w/ specified axis angles.*
      ```lua
      local quat: cQuat = math.quat:fromAxisAngle(
      float: x,
      float: y,
      float: z,
      float: angle
      )
      ```

   * ## math.quat:toEuler() - *shared*
      ✨ *Retrieves euler angles from quat.*
      ```lua
      local float: x, float: y, float: z = self:toEuler()
      ```

   * ## math.quat:fromEuler() - *shared*
      ✨ *Creates a quat w/ specified euler angles.*
      ```lua
      local quat: cQuat = math.quat:fromEuler(
      float: x,
      float: y,
      float: z
      )
      ```