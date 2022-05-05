## ━ How to setup a vehicle?

1. Create a folder with your desired asset name under `files/assets/vehicle/`.

* **Non Clumping**:
    1. Asset's structure should be strictly as below attached:

        ![image](https://user-images.githubusercontent.com/48655846/157446323-7419c492-553d-4aa3-b14c-3fd2cd923890.png)

    2. Add your model named as `asset.dff`. **[Note: File name matters here, it must strictly be `asset.dff`]**
    3. Create a json file named as `asset.json` and configure based on your requirements as below attached: **[Note: File name matters here, it must strictly be `asset.json`]**

        ![image](https://user-images.githubusercontent.com/48655846/157447123-4eceeb4a-fff2-48bb-8b2e-b5644758a9ac.png)

* **Clumping**:
    1. Asset's structure should be strictly as below attached:

        ![image](https://user-images.githubusercontent.com/48655846/157446831-8c6f93de-8654-46fe-bec0-1fef335868fc.png)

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

        ![image](https://user-images.githubusercontent.com/89867985/162629699-0012bd67-290d-4dbe-b470-73d70495ea20.png)

3. Create a txd file named as `asset.txd` and drop your necessary textures into it & save. **[Note: File name matters here, it must strictly be `asset.txd`]**

## ━ How to configure a vehicle?

* **assetBase**: Default model whose properties vehicle element should inherit. **[Default: 400]**
* **assetTransparency**: Boolean indicating whether vehicle element should have transparency property. **[Default: false]**
* [**shaderMaps**](https://github.com/ov-sa/Assetify-Library/wiki/Module:-ShaderMaps): Required if you prefer to use any built in Assetify shaders for your vehicle.

## ━ How to boot a vehicle?

* Attach your vehicle name within `files/assets/vehicle/manifest.json`.
    ```json
    [[
      "yourVehicleName1",
      "yourVehicleName2",
      "yourVehicleName3"
    ]]
    ```
* Incase if you have enabled `autoLoad` under `settings/shared.lua` for vehicle assets then your vehicle shall be automatically loaded when you restart the library, either way you could use Assetify's APIs to dynamically load/unload them.
    ```lua
    assetify.loadAsset("vehicle", "yourVehicleName")
    assetify.unloadAsset("vehicle", "yourVehicleName")
    ```

## ━ How to use a vehicle?

* Use below mentioned API to set/change your vehicle's element model.
* Use the API server side if you prefer them to be synced.
    ```lua
    assetify.setElementAsset(yourVehicleElement, "yourAssetType", "yourAssetName", "yourClumpName", "yourClumpMaps")
    ```