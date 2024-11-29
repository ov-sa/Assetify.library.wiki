## » What's the Objective?
   Lua's way to simulate `Arrays`, `Objects` & `Classes` is possible only via `Tables` which pretty much explains how much worth it is. This custom modification of the built in `table` module was essentially needed for us due to artifacts when trying to insert/remove/unpack/pack indexes with nil/false values. This issue is fixed on newer Lua versions; However MTA is bound to an older version for compatibility reasons.

## » How to Import?
   It gets imported automatically by default whenever you initialize `assetify`.
   ```lua
   --Declare it globally only once
   loadstring(exports.assetify_library:import())()
   ```

## » APIs
   ℹ️ *Our extensions are written with backwards compatibility in mind; Expect your previous code to work as usual! However we recommend upgrading to newer syntax.*

   * ## table.length() - *shared*
      ✨*Retrieves the length of an existing table.*
      ```lua
      local int: result = table.length(
         table: baseTable
      )
      ```

   * ## table.pack() - *shared*
      ✨*Packs all specified values into an ordered table.*
      ```lua
      --Note: This preserves even nil/false values!
      local table: result = table.pack(
         ~: ...values
      )
      ```

   * ## table.unpack() - *shared*
      ✨*Unpacks all ordered values from an existing table.*
      ```lua
      --Note: This unpacks even nil/false values!
      local ~: ...values = table.unpack(
         table: baseTable,
         int: length --Optional
      )
      ```

   * ## table.encode() - *shared*
      ✨*Encodes specified table into a valid string.*
      ```lua
      local string: baseString = table.encode(
         table: baseTable
         string: encoding --Optional: If left unspecified, it'd fallback to vcl. Supported encodings: vcl & json.
      )
      ```

   * ## table.decode() - *shared*
      ✨*Decodes a valid encoded string into a table.*
      ```lua
      local table: baseTable = table.decode(
         table: baseString,
         string: encoding --Optional: If left unspecified, it'd fallback to vcl. Supported encodings: vcl & json.
      )
      ```

   * ## table.clone() - *shared*
      ✨*Clones an existing table.*
      ```lua
      local table: result = table.clone(
         table: baseTable,
         bool: isRecursive --Optional: Enabling this recursively clones all deeply nested tables. (If any)
      )
      ```

   * ## table.inspect() - *shared*
      ✨*Retrieves human readable format of the table.*
      ```lua
      local string: result = table.inspect(
         table: baseTable,
         bool: showHidden, --Optional: Enabling this recursively prints all available metadatas. (If any)
         int: limit --Optional: Recursive limit. By default its restricted to 1.
      )
      ```

   * ## table.print() - *shared*
      ✨*Prints human readable format of the table.*
      ```lua
      local string: result = table.print(
         table: baseTable,
         bool: showHidden, --Optional: Enabling this recursively prints all available metadatas. (If any)
         int: limit --Optional: Recursive limit. By default its restricted to 1.
      )
      ```

   * ## table.keys() - *shared*
      ✨*Retrieves a list of keys an existing table.*
      ```lua
      --Note: This retrieves keys even the ones allocated w/ nil/false values!
      local table: result = table.keys(
         table: baseTable
      )
      ```

   * ## table.insert() - *shared*
      ✨*Inserts specified value into an existing table.*
      ```lua
      --Syntax #1:
      local bool: result = table.insert(
         table: baseTable,
         int: index,
         ~: value, --This can be of any type even nil/false! All adjacent siblings will be pushed down the stack to maintain ordering.
         bool: isForced --Optional: Enabling this forces the value to be inserted.
      )

      --Syntax #2:
      --Note: This syntax is used to append values at the end of the stack by default.
      local bool: result = table.insert(
         table: baseTable,
         ~: value --This can be of any type even nil/false! All adjacent siblings will be pushed down the stack to maintain ordering.
      )
      ```

   * ## table.remove() - *shared*
      ✨*Removes specified index from an existing table.*
      ```lua
      local ~: value = table.remove(
         table: baseTable,
         int: index --This works with indexes having values of any type even nil/false! All adjacent siblings will be pulled up the stack to maintain ordering.
      )
      ```

   * ## table.forEach() - *shared*
      ✨*Loops throughout the numeric indexes of the table while retrieving its value.*
      ```lua
      --Note: This works even for the indexes allocated w/ nil/false values!
      local bool: result = table.forEach(
         table: baseTable,
         function: exec(int: index, ~: value)
      )
      ```