## ━ How to setup a character?

1. Create a folder with your desired asset name under `files/assets/character/`.

* **Non Clumping**:
    1. Asset's structure should be strictly as below attached:

        ![image](https://user-images.githubusercontent.com/48655846/157415224-bf3516b9-2d6c-4723-9934-545c54cc1fce.png)

    2. Add your model named as `asset.dff`. **[Note: File name matters here, it must strictly be `asset.dff`]**
    3. Create a json file named as `asset.json` and configure based on your requirements as below attached: **[Note: File name matters here, it must strictly be `asset.json`]**

        ![image](https://user-images.githubusercontent.com/48655846/157416248-0ab0f995-21b7-4f54-9d2b-66ee30d7fa39.png)

* **Clumping**:
    1. Asset's structure should be strictly as below attached:

        ![image](https://user-images.githubusercontent.com/48655846/157446643-305dc6e6-12a3-4f88-b3fe-17ae9e57cc3a.png)

    2. Add your model's clumps under `clump`. **[Note: File namings doesn't matter since they are referenced under `asset.json`]**
    3. Create a json file named as `asset.json` and configure based on your requirements as below attached: **[Note: File name matters here, it must strictly be `asset.json`]**
    4. Add your clump names under `assetClumps` config as highlighted below.
       ```lua
       "assetClumps": {
           "yourClumpName1": "clumpFileName1",
           "yourClumpName2": "clumpFileName2",
           "yourClumpName3": "clumpFileName3"
       }
       ```

        ![image](https://user-images.githubusercontent.com/89867985/162629557-e3fa9e65-7e7a-41c8-96b5-d66b9e40748e.png)

3. Create a txd file named as `asset.txd` and drop your necessary textures into it & save. **[Note: File name matters here, it must strictly be `asset.txd`]**

## ━ How to configure a character?

* **assetBase**: Default model whose properties character element should inherit. **[Default: 7]**
* **assetTransparency**: Boolean indicating whether character element should have transparency property. **[Default: false]**
* [**shaderMaps**](https://github.com/ov-sa/Assetify-Library/wiki/Module:-ShaderMaps): Required if you prefer to use any built in Assetify shaders for your character.

## ━ How to boot a character?

* Attach your character name within `files/assets/character/manifest.json`.
    ```json
    [[
      "yourCharacterName1",
      "yourCharacterName2",
      "yourCharacterName3"
    ]]
    ```
* Incase if you have enabled `autoLoad` under `settings/shared.lua` for character assets then your character shall be automatically loaded when you restart the library, either way you could use Assetify's APIs to dynamically load/unload them.
    ```lua
    assetify.loadAsset("character", "yourCharacterName")
    assetify.unloadAsset("character", "yourCharacterName")
    ```

## ━ How to use a character?

* Use below mentioned API to set/change your ped/player's element model.
* Use the API server side if you prefer them to be synced.
    ```lua
    assetify.setElementAsset(yourPedElement, "yourAssetType", "yourAssetName", "yourClumpName", "yourClumpMaps")
    ```