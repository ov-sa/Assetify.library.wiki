## 📦 Library Setup

- #### 🔗 Download Library:
   - Visit Assetify.library's [releases](https://github.com/ov-sa/Assetify.library/releases).
   - Download the latest build.

- #### 📁 Setup Library:
   - Unzip the package.
   - Drag and drop the **[Library]** folder into `YourMTAFolder/server/mods/deathmatch/resources`.

- #### ⚙️ Configuration Library:
   - `assetify_library/settings/server.lua`
   - `assetify_library/settings/shared.lua`

- #### 🔧 Boot Library:
   ```bash
   # Refresh library
   refresh

   # Grant library permissions
   aclrequest allow assetify_library all

   # Start the library
   start assetify_library
   ```

- #### 🌐 Setup Webserver:
   - Install [Assetify.webserver](https://github.com/ov-sa/Assetify.webserver)
   - Follow its [wiki instructions](https://github.com/ov-sa/Assetify.webserver/wiki)

## 🧩 Library Initialization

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


🌟 **Pro Tip:** Always ensure the library is started before resources that depend on it!