## 📦 Initial Setup

1. 🔗 Download the Latest Release
   - Visit [Assetify.library release](https://github.com/ov-sa/Assetify.library/releases).
   - Download the latest build

2. 📁 Library Placement
   - Unzip the package.
   - Drag and drop the **[Library]** folder into `YourMTAFolder/server/mods/deathmatch/resources`.

3. ⚙️ Configuration
   - Modify settings in:
     * `assetify_library/settings/server.lua`
     * `assetify_library/settings/shared.lua`

4. 🔧 Console Commands
   ```bash
   # Refresh library
   refresh

   # Grant library permissions
   aclrequest allow assetify_library all

   # Start the library
   start assetify_library
   ```

5. 🌐 Webserver Setup
   - Install [Assetify.webserver](https://github.com/ov-sa/Assetify.webserver)
   - Follow its [wiki instructions](https://github.com/ov-sa/Assetify.webserver/wiki)

## 🧩 Module Initialization

### Importing Assetify in Your Resource

```lua
-- Global initialization (do this only once)
loadstring(exports.assetify_library:import())()

-- Optional: Import all modules and features
loadstring(exports.assetify_library:import("*"))()
```

## 📘 Asset Setup Guidelines

### Important Recommendations

- 📖 **Prerequisite:** Read the [FAQs](https://github.com/ov-sa/Assetify-Library/wiki/Glossary:-FAQs)
- 🗂️ Navigate to the sidebar's **Assets** section
- 🔍 Select your desired asset-pack for detailed information

---

🌟 **Pro Tip:** Always ensure the library is started before resources that depend on it!