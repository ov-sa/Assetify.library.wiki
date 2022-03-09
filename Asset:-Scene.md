## ━ How to setup a scene?

1. Create a folder with your desired asset name under `files/assets/scene/`.
2. Asset's structure should be strictly as below attached:

    ![image](https://user-images.githubusercontent.com/48655846/157397836-ccaff410-8371-4310-9823-3097b94092b7.png)
3. All your model/collision asset files must go under `dff/col` respectively without any doubt. **[Note: File namings doesn't matter since they are referenced under `scene.IPL`]**

    ![image](https://user-images.githubusercontent.com/48655846/157398517-54cd25e0-1886-4742-80b4-a2a668e94395.png)
    ![image](https://user-images.githubusercontent.com/48655846/157398843-e1672e8c-6e6d-48f3-9c09-661361c6cc5c.png)
4. Create a txd file named as `asset.txd` and drop your necessary textures into it & save. **[Note: File name matters here, it must strictly be `asset.txd`]**
5. Create a ipl file named as `scene.ipl` and add your necessary datas under it. **[Note: Model name within the IPL must strictly match w/ dff/col names as highlighted below since the library links them using via IPL]**

    ![image](https://user-images.githubusercontent.com/48655846/157399831-8c2cd2c1-26bf-42b1-a4e1-9f004de47e56.png)
6. Create a json file named as `asset.json` and configure based on your requirements as below attached: **[Note: File name matters here, it must strictly be `asset.json`]**

    ![image](https://user-images.githubusercontent.com/48655846/157400948-a0717d91-d456-4501-9bdf-770372949222.png)

## ━ How to configure a scene?

* **streamRange**: Range b/w which scene elements should be streamed in [0 - 300].  **[Default: 170]**
* **enableLODs**: Boolean whether the scene elements should be using LODs. Enabling this makes elements to be visible from distant beyond default streaming limit.  **[Default: false]**
* **sceneDimension**: Your preferred scene dimension for the created scene elements. **[Default: 0]**
* **sceneInterior**: Your preferred scene interior for the created scene elements.  **[Default: 0]**
* **sceneOffset**: Useful for mass movement of scene elements without modifying/re-exporting IPL. For example `{"x": 0, "y": 0, "z": 2000}` would move the entire  scene elements at a `z` height of 2000 relative to the IPL's z coord.  **[Default: {"x": 0, "y": 0, "z": 0}]**
* **shaderMaps**: Required if you prefer to use any built in Assetify shaders for your scene. For example control/bump maps etc.

## ━ How to boot a scene?

* Attach your scene name within `files/assets/scene/manifest.json`.
    ```json
    [[
      "yourSceneName1",
      "yourSceneName2",
      "yourSceneName3"
    ]]
    ```
* Incase if you have enabled `autoLoad` under `settings/shared.lua` for scene assets then your scene shall be automatically loaded when you restart the library, either way you could use Assetify's APIs to dynamically load/unload them.
    ```lua
    assetify.loadAsset("scene", "yourSceneName")
    assetify.unloadAsset("scene", "yourSceneName")
    ```

## ━ How to apply control/bump maps?

1. Configure your shader-maps' `control` sub config as below structured.
2. Incase if you are using multiple control maps per scene texture, layering follows the top->bottom direction.
3. Its optional to use omit/use any channel you want to use per control [`red`, `green`, `blue`].
4. Bump for specified channel/control should be attached under `bump`
5. All control/bump related shader-maps should be under `files/assets/scene/sceneName/map/control/`.
```json
"shaderMaps": {
    "control": {
        "yourTextureName": [
            {
                "control": "control/yourTextureName/road/control.png",
                "bump": "control/yourTextureName/road/bump.png",
                "red": {"map": "control/texture/grass/2/albedo.jpg", "bump": "control/texture/grass/2/bump.jpg", "scale": 600}
            },
            {
                "bump": "control/yourTextureName/bump.jpg",
                "red": {"map": "control/texture/sand/1/albedo_50a.png", "scale": 600},
                "green": {"map": "control/texture/grass/1/albedo.jpg", "bump": "control/texture/grass/1/bump.jpg", "scale": 600},
                "blue": {"map": "control/texture/sand/1/albedo_50a.png", "scale": 600}
            }
        ]
    }
}
```
![image](https://user-images.githubusercontent.com/48655846/157406479-73c978f5-7cd7-4a76-bd68-8b1d385f171d.png)
