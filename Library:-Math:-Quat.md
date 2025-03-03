## » Overview
   Quaternions are a mathematical construct that extends the concept of complex numbers into four dimensions, comprising one real component and three imaginary components. Renowned for their ability to represent rotations in three-dimensional space with remarkable precision, quaternions offer several advantages over traditional representations such as Euler angles and rotation matrices.

   A key benefit is their inherent resistance to gimbal lock — a phenomenon where the orientation becomes indeterminate due to the constraints of traditional rotational systems. In addition to their application in computer graphics, robotics, and aerospace, quaternions also serve as versatile tools in various branches of mathematics, enabling efficient computations and transformations across multiple domains. Their unique properties make quaternions an essential element in developing sophisticated algorithms for 3D modelling, animation, and simulation.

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